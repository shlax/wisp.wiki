Simple implementation of the actor model with streams api

[Hello world](https://github.com/shlax/wisp/blob/main/src/test/scala/org/wisp/test/wiki/HelloWorld.scala)

```scala
class HelloActor(inbox:Inbox) extends AbstractActor(inbox){
  override def accept(from: ActorLink): PartialFunction[Any, Unit] = {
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