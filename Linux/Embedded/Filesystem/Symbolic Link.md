## I. Overview
![[Pasted image 20250915210356.png]]
- [[Symbolic Link]] or `symlink` in [[Linux]] is a special type of file that acts as a pointer or reference to another file or directory.
- Unlike hard link, which point directly to the data on the disk, a [[Symbolic Link]] contains a path to the target file or directory, which is essential as a [[Shortcut]] or [[Alias]], allowing us to access the target from a different location in the filesystem.
- The main characteristics of the [[Symbolic Link]]
	- **Pointer to path**: store the path to the target file or directory, not the actual data
	- **Can cross filesystem**: unlike hard links, `symlinks` can point to files or directories on different filesystems.
	- **Can point to non-existent file**: it can exist even if the target file or directory is missing.
	- **Independent inode**: has its own separate `inode` from its target.
	- **Flexible**: can point to other files, directories, or event different `symlinks`.
- **The permission of the `symlink` is ignored, and let it to be totally determined by the permission of the target**.
## II. Creation
- The [[Symbolic Link]] is created using the `ln` [[CLI]] with the `-s` option
```sh
ln -s [target] [link_name]

# Example
ln -s /home/user/documents/file.txt /home/user/desktop/file_link
```
## III. Application
- **Convenience and Organization**: allows users to access files and directories form multiple locations without having to duplicating data. (e.g. linking a frequent used file to the desktop)
- **Managing file versions**: used to manage the different versions of the software (e.g. a `symlink` name `python` can point to a specific version such as `/usr/bin/python -> /usr/bin/python3.9`), allowing easy update by changing the target of the `symlink`.
- **Filesystem flexibility**: enable referencing files across different filesystems or partitions unlike hard link.
- **Configuration management**: used in configuration files to point to different settings or environments (e.g. a web server can use a `symlink` to point to the active configuration file `/etc/nginx/nginx.conf -> /etc/nginx/configs/production.conf`).
- **Simplifying path**: used to shorten complex paths.
- **Backward compatibility**: ensure compatibility when software expects file or directories in specific locations (e.g. linking legacy paths to new locations after a system upgrade `/bin -> /usr/bin`).
	- Another example, is the usage of the `.so` [[Symbolic Link]] in **libc** to manage the version and to ensure the backward compatibility of the software.
- **Disk optimization**: instead of having to copy large files, `symlink` provide access to the same file from multiple locations, saving disk space.
- **Managing shared resources**: `symlink` can point to shared libraries, datasets or resources, making them accessible to multiple users or applications.