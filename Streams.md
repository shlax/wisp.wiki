Stream is based on [HasNext](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/HasNext.scala) =>  [Next](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/Next.scala)/[End](https://github.com/shlax/wisp/blob/main/src/main/scala/org/wisp/stream/iterator/message/End.scala) messages where
* HasNext: is propagated upstream (from sink to source)
* Next/End: is propagated downstream (from source to sink )
