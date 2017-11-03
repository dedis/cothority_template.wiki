## Example: the template app

The template app is a good starting point to learn how to add a service into a conode, and then talk to it.

We will look at the app, which is a client that talks to the server (one conode). Then we'll see how to start the server and interact with it. The protocol running inside the server is discussed in [[TemplateProtocol]]. Finally we will see how to use the test.sh script to do integration testing.

[[pieces.png]]

### The app

First look at the `app.go` file in the base-directory of `cothority_template`. 
It defines a command-line interface that accepts a debug level. In this example, there are two 
commands:

* `time` - measures the time needed to contact all nodes in a tree
* `count` - returns how many requests have been made so far

Both commands take as an argument the group-definition file that defines which nodes
to contact.

We use [the urfave/cli package](https://godoc.org/gopkg.in/urfave/cli.v1) to define the different commands. 
In this template, a standard-flag of `-d` is added that takes a debug-level 
to change the output of our app during debugging. If you need more commands, 
you can simply add more of the `Name`/`Action`. More options are available from the CLI package, see the GoDoc documentation on it, linked above.

```go
func main() {
	app := cli.NewApp()
	...
	app.Commands = []cli.Command{
		{
			Name:      "time",
			Action:    cmdTime,
		},
		{
			Name:      "counter",
			Action:    cmdCounter,
		},
	}
	...
	app.Run(os.Args)
}
```

#### The command

The `cmdTime` and `cmdCounter` are very similar, so let's look at one, the `cmdTime`:

```
// Returns the time needed to contact all nodes.
func cmdTime(c *cli.Context) error {
	log.Info("Time command")
	roster := readGroup(c)
	client := template.NewClient()
	resp, err := client.Clock(roster)
	if err != nil {
		log.Fatal("When asking the time:", err)
	}
	log.Infof("Children: %d - Time spent: %f", resp.Children, resp.Time)
	return nil
}
```

Here, we make a new client and use it to execute the "Clock" method in the server.

A cothority server has one or more services loaded into it at compile time via package import. In this case, we'll be compiling the server to include our one service, with the Clock and Count methods in it.

For more information about how a service is written, see [[TemplateService]].

### Running it

The easiest way to run the status app is to use the `test.sh` script. This script
takes care of incorporating our service and protocol into a `cothority`-skeleton
so that it will be run and can be contacted from the outside.

To see how this works, uncomment the `#STATICDIR=test` and run `./test.sh`
once. This will create a directory `test`. Type the following to change into that
directory and see its contents:

```
cd test
ls
```

You see that the `test.sh`-script created a `cothority`-binary that can be run
to offer the service we just wrote. For simulations, three conodes are
defined in `co1`, `co2`, `co3` and their respective definition in `co1/config.toml`
and the usable `co1/group.toml`-file. The `test.sh`-script automatically generates
a `group.toml` containing the first two conodes. It looks something like:

```
[[servers]]
  Address = "tcp://127.0.0.1:2002"
  Public = "wxbIMiZ6eOdpYjL8K5xAwVQlCXGPvVYAsc5v8sWlxtI="
  Description = "New Cothority 1"
[[servers]]
  Address = "tcp://127.0.0.1:2004"
  Public = "dUKrAmIqz8WcDW5MRLf4+iVcKPl45hq1MdjBQiV/mok="
  Description = "New Cothority 2"
```

The public keys will differ in your case. If you want to run the cothorities
manually, you will have to give the correct configuration, like:

```
./cothority -c co1/config.toml -d 3
```

Here `-d 3` is added for debugging-output. In a second window, run

```
./cothority -c co2/config.toml -d 3
```

To run a request, in a third window, type:

```
./cothority_template time group.toml
```

And it will output the time needed to contact all nodes.

### The test

As we do pre-test-driven development in DEDIS, we propose you start with writing the
integration-test in a bash-file that reflects what you really want to do with the app.

The beginning of the file holds definitions of variables, for testing out we propose
you uncomment the following one to:

```
STATICDIR=test
```

This will create the app in a directory `test` and allow for changing the bash-
file without having to recompile. Looking at `test.sh`, you see the `main`-function:

```
main(){
    startTest
    build
    test Build
    test Time
    test Count
    stopTest
}
```

The most important lines here are the `test .*`-lines that indicate what tests
to run. `test Build` first sets up the environment, then calls the function 
`testBuild` and finally cleans up - mostly killing the `cothority`- and app-binary.
If the app needs setup- and configuration-steps, those should be tested first,
then the actual function.

Here is a good place to think about your app and reflect how a user should interact
with it. If it is difficult to write this integration-test for your app, probably
a user will also have difficulties with your app. So keep it simple and clear!

Let's look at the `testTime`-function:

```
testTime(){
    testFail runTmpl time
    testOK runTmpl time group.toml
    testGrep Time runTmpl main group.toml
}
```

First we check that the app fails when asked to report the `time` without a
group.toml-file. `testFail` runs the command and checks that the exit-code is
different from `0`. In BASH-language, an exit-code of `0` is `success`, which is
different behaviour than in C, where `0` often means `false`.

Then we check that the app runs when given a group.toml-file using `testOK`. 

Finally we check that the binary returns a `Time`-string when asked about the
time.

# Acknowledgement

This text is based on a first version written by Matthieu Girod - thank you very much!