[Test branch](https://github.com/laurynas-biveinis/unodb/commit/fdd73794827866575ff0a2b1e130097ae8e8ce6d), including [art_map at this commit](https://github.com/justinasvd/art_map/tree/a8ee76b769064fc8a94797dc95f0c7f0f2e23280)

Value size fixed at eight bytes to avoid having to deal with differences in value construction.

**key prefix** operation microbenchmarks: split slower by 23%, cut by 19%, prepend faster by 33%, get shared length about the same.

**Node4** microbenchmarks: tree sizes about the same with art_map being slightly larger, except for shrinking tests, where it is slightly smaller. Speed: inserts are faster for smaller trees (17% dropping off to 5%) until 32768 elements, where they become 5%-9% slower. Scans 3%-8% slower. Random searches 1%-2% slower. Deletes 0%-87% slower. N16->N4 shrinking 6%-76% slower.

**Node16**: tree sizes about the same with art_map being 1%-10% smaller, except for shrinking tests where it reports to be 4x smaller (!). N4->N16 sequential growing 5%-15% until 4096 size, when it becomes 30% slower. Random growing 8%-11% faster with a 0% outliers at 512 and 16383 sizes. Sequential inserts 5%-6% faster. Random inserts 1%-10% slower. Scans 5%-30% slower, with much larger variance. Random searches almost identical. Deletes 8%-23% slower. N48->N16 shrinking 3%-6% faster for small trees, 9%-155% slower for large trees.