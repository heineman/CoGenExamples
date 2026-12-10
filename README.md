# CoGen examples

## fibonacci

Demonstrates the use of CoGen to be able to generate different implementations of the Fibonacci function in both Java and Scala

Choose any of the Main files and execute the XXXDirectToDiskMain object at the end of the file. This will generate code
within `target` in specific directories. Open a terminal in these directories and type `sbt test` to validate that the 
generated code compiles and computes the nth Fibonacci number properly.

* `sbt "runMain fibonacci.FibonacciJavaDirectToDiskMain"`
* `sbt "runMain fibonacci.FibonacciMainScalaDirectToDiskMain"`
* `sbt "runMain fibonacci.FibonacciRecursiveVariableMainScalaDirectToDiskMain"`
* `sbt "runMain fibonacci.FibonacciWithLucasJavaDirectToDiskMain"`
* `sbt "runMain fibonacci.FibonacciMainWithLucasScalaDirectToDiskMain"`

## equals

Demonstrates how to generate `equals(Object o)` methods in Java and Scala for small OO domains.

* `sbt "runMain equals.EqualsJavaDirectToDiskMain"`
* `sbt "runMain equals.EqualsScalaDirectToDiskMain"`

The `eql` directory in `target` contains the output. Execute `sbt test` in this directory to validate the generated code.

## Hello World

The ubiquitous hello world example, with some small enhancements for arrays and such.

* `sbt "runMain helloworld.HelloWorldJavaDirectToDiskMain"`
* `sbt "runMain helloworld.HelloWorldScalaDirectToDiskMain"`

The `helloworld` directory in `target` contains the output. Execute `sbt test` in this directory to validate the generated code.
