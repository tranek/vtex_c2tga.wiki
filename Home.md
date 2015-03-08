# vtex_c File Structure
## Headers
### Main File
* 4 bytes: header description
* 4 bytes: header version
* 4 bytes: ?
* 4 bytes: number of blocks

### Block Headers
* 4 bytes: Block name (RERL, REDI, NTRO, and/or DATA). RERL seems to be optional.
* 4 bytes: offset from this location where this block starts
* 4 bytes: length of block
