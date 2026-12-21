# Day 17 — Digital Forensics and File Recovery

- **Difficulty** 5/10
- **My interest** 7/10
- **Usefulness** 10/10

File recovery was new to me. I looked at file contents byte by byte with `xxd` and worked with a hex editor to repair a damaged file header. The useful idea was that a file signature, or magic bytes, can help identify the format and guide recovery when the header is damaged.

I also used ExifTool to inspect file metadata. This was one of my favorite lessons so far because I got to see how the bytes and metadata can tell you different things about the same file.
