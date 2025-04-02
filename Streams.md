Stream is based on [HasNext](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/HasNext.scala) => [Next](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/Next.scala)/[End](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/End.scala) messages where
* [HasNext](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/HasNext.scala): is propagated upstream (from [Sink](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/Sink.scala) to [Source](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/Source.scala))
* [Next](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/Next.scala)/[End](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/End.scala): is propagated downstream (from [Source](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/Source.scala) to [Sink](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/Sink.scala))

soo in configuration with one source, one worker and one sink

![stream](https://raw.githubusercontent.com/wiki/shlax/wisp/img/stream.drawio.svg)

1. message (HasNext) is going to be send from **sink** to **worker** 
2. message (HasNext) is going to be send **worker** to **source**
3. message (Next/End) is going to be send **source** to **worker**
4. message (Next/End) is going to be send **worker** to **sink**
5. message (HasNext) is going to be send from **sink** to **worker** and so on ... until stream ends

The above situation as [example](https://github.com/shlax/wisp/blob/main/src/test/scala/org/wisp/test/wiki/Streams.scala) where `system` is [ActorSystem](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/ActorSystem.scala) 

```scala
// test data
val data = 1 to 3
// create graph builder
val graph = StreamGraph(system)
// convert data to Source
val source = data.asSource
// create stream from source then add 1 and print result
val stream = graph.from(source).map(_ + 1).to(println)
// start execution and wait for completion
Await.ready(stream.start(), 1.second)
```

## Topology

**Multiple workers**

Process stream in multiple threads

![Multiple workers](https://raw.githubusercontent.com/wiki/shlax/wisp/img/workers.drawio.svg)

```scala
// create stream
val stream = graph.from(source).as{ src =>
  
  // create worker 1
  val w1 = src.map(i => {
    Thread.sleep(10)
    "w1:"+i
  }).to(println) // to sink 1 
  
  // create worker 2
  val w2 = src.map(i => {
    Thread.sleep(20)
    "w2:"+i
  }).to(println) // to sink 2
  
  Seq(w1, w2)
}
// start execution and wait for completion
Await.ready(Future.sequence(stream.map(_.start())), 1.second)
```

---

**Zip**

Combine multiple streams into one

![Multiple workers](https://raw.githubusercontent.com/wiki/shlax/wisp/img/zip.drawio.svg)

```scala
// create stream
val stream = graph.from(source).as { src =>

  // create worker 1
  val w1 = src.map(i => {
    Thread.sleep(10)
    "w1:" + i
  })

  // create worker 2
  val w2 = src.map(i => {
    Thread.sleep(20)
    "w2:" + i
  })

  // zip streams
  graph.zip(Seq(w1, w2)).to(println)
}
// start execution and wait for completion
Await.ready(stream.start(), 1.second)
```

---

**Split**

Duplicate current stream

![Multiple workers](https://raw.githubusercontent.com/wiki/shlax/wisp/img/split.drawio.svg)

```scala
// create stream
val stream = graph.from(source).as { src =>

// duplicate stream so each worker will receive each item
src.split{ split =>

  // create worker 1
  val w1 = split.next().map(i => {
    Thread.sleep(10)
    "w1:" + i
  }).to(println) // to sink 1

  // create worker 2
  val w2 = split.next().map(i => {
    Thread.sleep(20)
    "w2:" + i
  }).to(println) // to sink 2

  Seq(w1, w2)
}

}
// start execution and wait for completion
Await.ready(Future.sequence(stream.map(_.start())), 1.second)
```

## Source

[Source](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/Source.scala) is iterator more suitable for messaging than combines `hasNext()` with `next()` to one operation `next():Option[?]`.
 
## Sink

[Sink](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/Sink.scala) is collector of values that terminates stream.

## Examples
[Jdbc/SQL](https://github.com/shlax/wisp/blob/main/src/test/scala/org/wisp/test/wiki/SqlHelloWorld.scala#L52) - processing data from SQL server
