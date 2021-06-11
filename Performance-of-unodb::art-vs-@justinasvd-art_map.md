[Test branch](https://github.com/laurynas-biveinis/unodb/commit/fdd73794827866575ff0a2b1e130097ae8e8ce6d), including [art_map at this commit](https://github.com/justinasvd/art_map/tree/a8ee76b769064fc8a94797dc95f0c7f0f2e23280)

Value size fixed at eight bytes to avoid having to deal with differences in value construction.

key prefix operation microbenchmarks: split slower by 23%, cut by 19%, prepend faster by 33%, get shared length about the same.

Node4 microbenchmarks: tree sizes about the same with art_map being slightly larger, except for shrinking tests, where it is slightly smaller.