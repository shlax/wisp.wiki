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
