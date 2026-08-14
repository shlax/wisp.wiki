Simple implementation of the actor model with streams api

* Actors can be garbage collected after reference is lost
* Implements java.util.concurrent.Flow interface

[Hello world](https://github.com/shlax/wisp/blob/main/src/test/scala/org/wisp/test/wiki/HelloWorld.scala)

```scala
class HelloActor(inbox:ActorScheduler[String, Nothing]) extends AbstractActor(inbox){
  override def apply(from: Link[Nothing, String]): String => Unit = println
}

// create ActorSystem and close it
ActorSystem() | { system =>
  //  create hello actor
  val link : Link[String, Nothing] = system.create(HelloActor(_))
  //  send message
  link << "Hello world"
}
```

[Ask hello world](https://github.com/shlax/wisp/blob/main/src/test/scala/org/wisp/test/wiki/AskHelloWorld.scala)

```scala
class SquaredActor(inbox: ActorScheduler[Int, String]) extends AbstractActor(inbox) {
  override def apply(from: Link[String, Int]): Int => Unit = { i =>
      // send message back
      from << s"$i squared is ${i * i}"
  }
}

// create ActorSystem and close it
ActorSystem() || { system =>
  // given ExecutionContext = system

  //  create hello actor
  val link : Link[Int, String] = system.create(SquaredActor(_))

  //  send message
  link.ask(2).onComplete{ (v : Try[String]) =>
    // precess response
    println(v.get)
  }

}
```

[Actor from function](https://github.com/shlax/wisp/blob/main/src/test/scala/org/wisp/test/wiki/PingPong.scala)

```scala
enum PingPongMessage {
    case Ping, Pong
}

// create ActorSystem and close it
ActorSystem() || { system =>
  // given ExecutionContext = system
  
  // create actor that consumes PingPongMessage.Ping.type and responds with PingPongMessage.Pong.type
  val actor = system.apply[PingPongMessage.Ping.type , PingPongMessage.Pong.type]( from => { value =>
    println(value) // prints Ping
    from << PingPongMessage.Pong // send Pong back
  })
  
  // send Ping
  val result = actor.ask(PingPongMessage.Ping)
  Await.result(result, 1.second)
  println(result.value.get) // prints Pong
  
}
```

Also partial functions can be used 

```scala
system.apply[PingPongMessage.Ping.type , PingPongMessage.Pong.type]( from => {
  case PingPongMessage.Ping => from << PingPongMessage.Pong
})
```

## Architecture

Link is Consumer of Messages. Message encapsulates value and Link to sender.

```scala
trait Link[-T, +R] extends Consumer[Message[T, R]]
class Message[+T, -R](val value:T, val sender:Link[R, T])
```

Actor is Link that schedules messages over ActorScheduler

```scala
trait Actor[-T, +R] extends Link[T, R]
  def apply(from:Link[R, T]) : T => Unit // will be called from ActorScheduler
  override def apply(m: Message[T, R]): Unit = 
    scheduler.schedule(m)
```
