Simple implementation of the actor model with streams api

* Actors can be garbage collected after reference is lost

[Hello world](https://github.com/shlax/wisp/blob/main/src/test/scala/org/wisp/test/wiki/HelloWorld.scala)

```scala
class HelloActor(inbox:ActorScheduler[Any]) extends AbstractActor(inbox){
  override def apply(from: ActorLink[Any]): PartialFunction[Any, Unit] = {
    case a => println(a)
  }
}

// create ActorSystem and close it
ActorSystem() | { system =>
  //  create hello actor
  val link = system.create(HelloActor(_))
  //  send message
  link << "Hello world"
}
```

[Ask hello world](https://github.com/shlax/wisp/blob/main/src/test/scala/org/wisp/test/wiki/AskHelloWorld.scala)

```scala
class HelloActor(inbox: ActorScheduler[Any]) extends AbstractActor(inbox) {
  override def apply(from: ActorLink[Any]): PartialFunction[Any, Unit] = {
    case a =>
      // send message back
      from << "Hello "+a
  }
}

// create ActorSystem and close it
ActorSystem() | { system =>
  given ExecutionContext = system

  //  create hello actor
  val link = system.create(HelloActor(_))

  //  send message
  link.ask("world").onComplete{ v =>
    // precess response
    println(v.get)
  }

}
```