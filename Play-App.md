## What is Play?

Play is an MVC framework that is used to build dynamic web applications using Java/Scala. Play provides all the benefits of using functional programming along with the benefits of an MVC framework. The result is a highly performant web application that can scale with increasing demands of the 3 V's of Big Data. 

We have a basic MVP of the Cartesian Product web app built with Play to query our Cassandra DB and display the results in a browser. 

## Develop workflow

Ensure that you have the following software on your local machine/VM:

- Java 8x
- Cassandra 3.11x
- Play 2.3x ([downloaded as Typesafe-Activator](https://playframework.com/documentation/2.3.x/Installing))
    - on mac `brew install typesafe-activator`
- An IDE of your choice:
    - Sublime Text 2x (has support for Play/Scala, and is the easiest, out-of-the-box solution for getting to work on development.)
    - Eclipse (this option has the best support for compiling & debugging, but requires additional configurations and software dependencies. I will create another Wiki if there is demand for using this.)
    - IntelliJ (Ultimate version only for Play support)

To Launch the app, navigate to the `cartesian_webapp` folder within this repo after you have cloned and d/l-ed to your local machine:

`$ cd cartesianproduct2/play_frontend/src/main/scala/cartesian_webapp`

Then execute `activator run` and open a browser to [http://localhost:9000](http://localhost:9000) to see the app running locally.

## Production workflow

