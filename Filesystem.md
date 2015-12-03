# Filesystem Abstraction

## Decision

We will use flysystem as our filesystem abstraction layer. 

## Reason

Framework already has planned to create a wrapper for the version 2 Flysystem package.  It 
has existing adapters for FTP, SFTP and Local wrappers. The AWS adapter might prove to be 
useful when rebuilding the media manager. 

## References

  - [Flysystem](https://github.com/thephpleague/flysystem)

