# Installing the Library
Currently, JARY is provided as an ELF64 shared module and must be compiled from the source code. Users must then load the `libjary.so` binary dynamically to use the module. The signature of all exposed functionality are all written in the `jary.h` header file within the `include/jary/` directory of the project source code. 

## Requirements
Compiling the shared module requires a couple of packages to be installed on your GNU/Linux system:
* cmake >= 3.22
* gcc >= 13.3
* sqlite3 >= 3.4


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
cmake --build ./build --target=jary
cmake --install ./build --component=jary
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

ingress user {
  field:
     name string
     activity string
}

rule count_root_fail_login {
  match:
    $user.name exact "root"
    $user.activity regex /failed/
    $user within 10s

  action:
    mark.mark("failed_" .. $user.name)
}

rule auth_brute_force {
  match:
    $user.activity regex /failed/
    $user within 10s

  condition:
    mark.count("failed_" .. $user.name) > 5

  output:
    "must've been the wind" 

  action:
    mark.unmark("failed_" .. $user.name)
}
```
The rule above essentially just created 2 rules named `count_root_fail_login` and `auth_brute_force`. The first rule will increment a counter by 1 whenever a user named root contained the word "failed" in the activity field. The second rule then will output the string "must've been the wind" if the counter that for that failed user reached 5 or more and then reset the counter.  

Next we'll need to create a program that'll feed the runtime with 10 user events.

```c
#include <jary.h>
#include <stdio.h>
#include <string.h>

static int callback(void *data, struct jyOutput *output)
{
	const char *value;

	// fill msg with the first value as string
	if (jary_output_str(output, 0, &value) != JARY_OK)
		return JARY_INT_CRASH; // crash the runtime

        *(char**) data = strdup(value);

	return JARY_OK;
}

int main(int argc, const char **argv)
{
	const char *filepath = argv[1];

	struct jary *jary;

	if (jary_open(&jary) != JARY_OK)
		goto PANIC;

	if (jary_compile_file(jary, filepath) != JARY_OK)
		goto PANIC;

	// create 10 failed logon event
	for (int i = 0; i < 10; ++i) {
                unsigned int event;

		if (jary_event(jary, "user", &event) != JARY_OK)
			goto PANIC;

		if (jary_field_str(jary, event, "name", "root") != JARY_OK)
			goto PANIC;

		if (jary_field_str(jary, event, "activity", "failed login") != JARY_OK)
			goto PANIC;
	}

	char *msg;

	if (jary_rule_clbk(jary, "auth_brute_force", callback, &msg) != JARY_OK)
		goto PANIC;

	if (jary_execute(jary) != JARY_OK)
		goto PANIC;

	printf("output: %s", *msg);

	goto FINISH;

PANIC:
	fprintf(stderr, "%s", jary_errmsg(jary));

FINISH:
	jary_close(jary);

	return 0;
}
```

Finally all we need to do is compile and run it:

```sh
gcc ./main.c -ljary -o example

./example rule.jary
```

If you see the following strings printed on your terminal, then congrats! You just used Jary for the first time.

```
output: must've been the wind
```
# What's next?
Check out the API reference and rule reference wiki page to fully understand what we have created.
* API reference page: \<insert link\> 
* Rule reference page: \<insert link\>