# Compatibility

We aim for different versions of FEF to be somewhat compatible with each other. Versioning and compatibility is described on the [Versioning](https://github.com/jiricekcz/fef-specification/blob/main/Versioning.md) page of the specification.

## Forward compatibility

Changes that are forward compatible can be released frequently. It includes, for example, adding metadata records.

## Backwards compatibility

Changes that are only backwards compatible should be released as part of larger release packages, because it requires all users to updagrade their parsers.

## Breaking changes

Breaking changes should be avoided at all cost. Design descisions must be taken to eliminate the need for backwards incompatible changes. 