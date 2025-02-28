![Architecture](https://github.com/mlapid-ya/hft-simulation/blob/main/docs/Architecture.svg)

# Redis

## Redis Producer

During the producer closing, the stream is flushed. This is done to prevent a time gap in data.

## Redis Consumer

During the consumer closing, a consumer group is destroyed. The reason is that if a producer dies, we would want to reset the consumer group state.

# MongoDB

For long-term storage, Mongo's [time-series collections](https://www.mongodb.com/docs/manual/core/timeseries-collections/) are utilised. Note that timestamp uniqueness should be handled in the code, since time-series collections do not support [unique indexes](https://www.mongodb.com/docs/manual/core/timeseries/timeseries-index/#prohibited-indexes).