# Installing the Library
Currently, JARY is provided as an ELF64 shared module and must be compiled from the source code. Users must then load the `libjary.so` binary dynamically to use the module. The signature of all exposed functionality are all written in the `jary.h` header file within the `include/jary/` directory of the project source code. 

## Requirements
Compiling the shared module requires a couple of packages to be installed on your GNU/Linux system:
* cmake >= 3.22
* gcc >= 13.3
* libsqlite3 >= 3.4


## Get the source
The source code can be downloaded from the repo using git:
```sh
git clone https://github.com/CTRLRLTY/JARY.git
```
Then switch to the `latest` branch:
```sh
cd JARY
git switch latest
```
## Compiling the library
Configure the `cmake` project into a `build` folder as a **release** build: 
```sh
cmake -DCMAKE_BUILD_TYPE=Release -S . -B ./build
```
Other options that can effect the build process can be checked by using the `-LH` flag on the build directory:
```sh
cmake -LH ./build/
```
Reconfigure the build directory to include other options. Finally compile the shared module and install it:
```sh
sudo cmake --build ./build --target=jary --target=mark
sudo cmake --install ./build 
sudo ldconfig
```

# Example in C
> Readers are required to understand C to follow this section  

Let's see a simple example on how to use the Library. First, setup the project directory:
```sh
mkdir example
cd example
```
Create a `rule.jary` rule file containing the following code:

```
import mark

// define the expected structure of the user event
ingress user {
  field:
     name string
     activity string
}

rule count_root_fail_login {
  match:
    // Match only if the name of the user is root
    $user.name exact "root"
    // Match only if the activity of the user is "failed login"
    $user.activity exact "failed login"

    // only check for user event within the last 10 seconds
    $user within 10s 

  action:
    // increment failed_root counter by 1
    mark.mark("failed_root")
}

rule auth_brute_force {
  match:
    // Match only if the activity of the user is "failed login"
    $user.activity exact "failed login"

    $user within 10s

  condition:
    // check if failed_<user> counter > 5
    mark.count("failed_" .. $user.name) > 5

  output: // The values here will be returned to the callback
    "must've been the wind" // 0th index

  action:
    // reset the counter to 0
    mark.unmark("failed_" .. $user.name)
}
```
The rule above essentially just created 2 rules named `count_root_fail_login` and `auth_brute_force`. The first rule will increment a counter by 1 whenever a user named **root** had a **failed login** activity. The second rule then will output the string "must've been the wind" if the counter for that failed user reached 5 or more and then reset the counter. 

> Rules are executed top to bottom

Next we'll need to create a program that'll feed the runtime with 10 user events.

```c
#include <jary.h>
#include <stdio.h>
#include <string.h>

// This function will be called each time auth_brute_force rule gets triggered.
// PARAM1 data  : Any value given as the 4th argument to jary_rule_clbk
// PARAM2 output: Contain values set by the output section in the rule
static int callback(void *data, const struct jyOutput *output)
{
	// Every outputted value lifetime ends when this function ends.
	// Do not refer outside of this function. Always copy.
	const char *value;

	// Get the first value of the output section as string
	if (jary_output_str(output, 0, &value) != JARY_OK)
		return JARY_INT_CRASH; // crash the runtime

	// Copy the value into the msg variable
	*(char **) data = strdup(value);

	return JARY_OK;
}

int main(int argc, const char **argv)
{
	const char *filepath = argv[1];

	// will be allocated if there's a compile error. Must be deallocated
	// using jary_free().
	char *compile_errmsg;

	// opaque pointer to the jary context
	struct jary *jary;

	if (jary_open(&jary) != JARY_OK)
		goto PANIC;

	switch (jary_compile_file(jary, filepath, &compile_errmsg)) {
	case JARY_OK:
                break;
        case JARY_ERR_COMPILE:
		goto COMPILE_FAIL;
	default:
		goto PANIC;
	}

	// create 10 user event
	for (int i = 0; i < 10; ++i) {
		// numeric handle to the created event
		// used to reference the event
		unsigned int event;

		// queue a user event
		if (jary_event(jary, "user", &event) != JARY_OK)
			goto PANIC;

		// set user.name = "root"
		if (jary_field_str(jary, event, "name", "root") != JARY_OK)
			goto PANIC;

		// set user.activity = "failed login"
		if (jary_field_str(jary, event, "activity", "failed login")
		    != JARY_OK)
			goto PANIC;
	}

	// This will contain the 1st value of the output section
	char *msg = "nothing?";

	// Attach a callback to auth_brute_force rule
	if (jary_rule_clbk(jary, "auth_brute_force", callback, &msg) != JARY_OK)
		goto PANIC;

	// Execute all rules
	if (jary_execute(jary) != JARY_OK)
		goto PANIC;

	printf("output: %s\n", msg);

	goto FINISH;

PANIC:
	fprintf(stderr, "%s\n", jary_errmsg(jary));
	goto FINISH;

COMPILE_FAIL:
	fprintf(stderr, "%s\n", compile_errmsg);
	jary_free(compile_errmsg);

FINISH:
	jary_close(jary);

	return 0;
}
```

Finally all we need to do is compile and run it:

```sh
gcc ./main.c -ljary -o example

./example ./rule.jary
```

If you see the following strings printed on your terminal, then congrats! You just used Jary for the first time.

```
output: must've been the wind
```
# What's next?
Check out the following documentation to understand the previous example in detail:
* API reference page: [`JARY/doc/c_api_reference.md`](https://github.com/CTRLRLTY/JARY/blob/master/doc/c_api_reference.md)
* Rule reference: [`JARY/doc/rule_reference.md`](https://github.com/CTRLRLTY/JARY/blob/master/doc/rule_reference.md)