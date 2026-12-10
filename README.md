# CoGen examples

## fibonacci

Demonstrates the use of CoGen to be able to generate different implementations of the Fibonacci function in both Java and Scala

Choose any of the Main files and execute the XXXDirectToDiskMain object at the end of the file. This will generate code
within `target` in specific directories. Open a terminal in these directories and type `sbt test` to validate that the 
generated code compiles and computes the nth Fibonacci number properly.

* `FibonacciJavaDirectToDiskMain`
* `FibonacciMainScalaDirectToDiskMain`
* `FibonacciRecursiveVariableMainScalaDirectToDiskMain`
* `FibonacciWithLucasJavaDirectToDiskMain`
* `FibonacciMainWithLucasScalaDirectToDiskMain`

## equals

Demonstrates how to generate `equals(Object o)` methods in Java and Scala for small OO domains.

* `EqualsJavaDirectToDiskMain`
* `EqualsScalaDirectToDiskMain`

## Hello World

The ubiquitous hello world example, with some small enhancements for arrays and such.

* `HelloWorldJavaDirectToDiskMain`
* `HelloWorldScalaDirectToDiskMain`
