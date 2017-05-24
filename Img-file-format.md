This is the format for "img" files, which are just a simple image format capable of storing multiple frames of equal size. This format is definitely not final!

# Header

* uint32 - Magic (should be 0x474D494D)
* uint32 - Width
* uint32 - Height
* uint32 - Frame count
* uint8 - Mip start
* uint8 - Mip count
* uint16 - Flags
* uint8[12] - Padding/unused

# Frames

After the header comes an array of offsets to frame/mip info. The length of this array is the number of frames multiplied by the total mip count.

* uint32 - Offset to the frame data start (relative to the start of the file)
* uint32 - Compressed image size
* uint32 - Flags (0x1 means RLE compressed)
* uint32 - Unused

# Frame data

The frame offset takes you to the actual frame data. It's just RGBA pixels (but remember that it may be compressed!)

# RLE compression

TODO