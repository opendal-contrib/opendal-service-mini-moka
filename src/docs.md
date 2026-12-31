## Capabilities

Depending on its configuration and the backing system, this service can expose:

- [ ] create_dir
- [x] stat
- [x] read
- [x] write
- [x] delete
- [x] list
- [ ] copy
- [ ] rename
- [ ] presign

Inspect the effective capability set with [`opendal_core::Operator::info`] and
[`opendal_core::OperatorInfo::capability`] after building an operator.

## Configuration

This service runs in-process and requires no environment variables or external
setup. [`crate::MiniMoka::default()`](crate::MiniMoka) builds an empty cache
without configuration. Optional capacity, expiration, and root settings are
available through the builder methods and [`crate::MiniMokaConfig`]; their
documentation defines accepted values and defaults.

## Notes

To better assist you in choosing the right cache for your use case,
Here's a comparison table with [moka](https://github.com/moka-rs/moka#choosing-the-right-cache-for-your-use-case)
