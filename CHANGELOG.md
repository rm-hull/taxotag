# Changelog

All notable changes to this project are documented here.

<!-- version list -->

## v0.1.4 (2026-12-23)

### Bug Fixes

- **head**: Avoid shadowing Interpreter import
  ([`240601a`](https://github.com/rm-hull/taxotag/commit/240601a70a7ad23f36e1cc128a54cf491e02291d))

- **scripts**: Validate model asset existence on revision tags
  ([`c4042c0`](https://github.com/rm-hull/taxotag/commit/c4042c0ee1395063cab1f01dbca479fbc830e236))

### Build System

- **deps**: Bump astral-sh/setup-uv from 10.2.0 to 10.3.0
  ([#12](https://github.com/rm-hull/taxotag/pull/12),
  [`0dd003f`](https://github.com/rm-hull/taxotag/commit/0dd003f5436d0841cf2e6acc14542a35b59b9b0d))

- **deps**: Bump astral-sh/setup-uv from 10.3.0 to 10.3.2
  ([#15](https://github.com/rm-hull/taxotag/pull/15),
  [`27acd1c`](https://github.com/rm-hull/taxotag/commit/27acd1c807c380e700fada6a15947a88a4e287d6))

- **deps**: Bump astral-sh/setup-uv from 10.3.2 to 10.3.3
  ([#17](https://github.com/rm-hull/taxotag/pull/17),
  [`a1e85ed`](https://github.com/rm-hull/taxotag/commit/a1e85edbb11cc94c92c519f503ab86de74bf84fd))

- **deps**: Bump astral-sh/setup-uv from 10.3.3 to 10.4.0
  ([#20](https://github.com/rm-hull/taxotag/pull/20),
  [`4854527`](https://github.com/rm-hull/taxotag/commit/4854527fe0e5778eb738709b7614f720306365fc))

- **deps**: Bump astral-sh/setup-uv from 10.4.0 to 10.4.2
  ([#22](https://github.com/rm-hull/taxotag/pull/22),
  [`71d78cf`](https://github.com/rm-hull/taxotag/commit/71d78cf0bcb21fab5eb10f4aea8c6020568ba09a))

- **deps-dev**: Bump uv from 0.12.20 to 0.12.23 ([#11](https://github.com/rm-hull/taxotag/pull/11),
  [`224c769`](https://github.com/rm-hull/taxotag/commit/224c769ba34695b90f31a0fb8f20d959e2bf4e33))

- **deps-dev**: Bump uv from 0.12.23 to 0.13.0 ([#13](https://github.com/rm-hull/taxotag/pull/13),
  [`b827300`](https://github.com/rm-hull/taxotag/commit/b82730079e3316a596a8b5261d808809dedb2be1))

- **deps-dev**: Bump uv from 0.13.0 to 0.13.4 ([#14](https://github.com/rm-hull/taxotag/pull/14),
  [`68cd670`](https://github.com/rm-hull/taxotag/commit/68cd6706ce57aa5b83ef77f09a21f08f63dc83fa))

- **deps-dev**: Bump uv from 0.13.10 to 0.13.13 ([#23](https://github.com/rm-hull/taxotag/pull/23),
  [`8d1f50c`](https://github.com/rm-hull/taxotag/commit/8d1f50c91d4c61d2e4d9cf62f05d90fcd0e1c5d1))

- **deps-dev**: Bump uv from 0.13.13 to 0.13.15 ([#24](https://github.com/rm-hull/taxotag/pull/24),
  [`07271ed`](https://github.com/rm-hull/taxotag/commit/07271edc9ad245325af0e2b39c6ed6f9170301a9))

- **deps-dev**: Bump uv from 0.13.4 to 0.13.6 ([#16](https://github.com/rm-hull/taxotag/pull/16),
  [`0ed7b1e`](https://github.com/rm-hull/taxotag/commit/0ed7b1e5642bd6b48dd180df319805913ebb69ca))

- **deps-dev**: Bump uv from 0.13.6 to 0.13.7 ([#18](https://github.com/rm-hull/taxotag/pull/18),
  [`4d1cd2d`](https://github.com/rm-hull/taxotag/commit/4d1cd2dbaf3ac7138248ac0d1fa894bf7e5edc92))

- **deps-dev**: Bump uv from 0.13.7 to 0.13.9 ([#19](https://github.com/rm-hull/taxotag/pull/19),
  [`b3fbfbe`](https://github.com/rm-hull/taxotag/commit/b3fbfbe70748f22be8a3a71718ea3c41e84dfd30))

- **deps-dev**: Bump uv from 0.13.9 to 0.13.10 ([#21](https://github.com/rm-hull/taxotag/pull/21),
  [`6a392a5`](https://github.com/rm-hull/taxotag/commit/6a392a5219249c4db4f5449a585376bd89a462e2))

### Code Style

- **scripts**: Format list comprehension in revision lookup
  ([`b049447`](https://github.com/rm-hull/taxotag/commit/b04944774334988864e39429fe51d12f75d5f8b2))

### Refactoring

- **ci**: Migrate dev extra to dependency group
  ([`0aaf465`](https://github.com/rm-hull/taxotag/commit/0aaf465c331f5f9dfbcd85a53bc6255c3d33e1b0))

- **deps**: Migrate dev dependencies to dependency-groups
  ([`abe1e13`](https://github.com/rm-hull/taxotag/commit/abe1e1333bc8972949ff6402be4056f55f985606))


## v0.1.3 (2026-10-03)

### Bug Fixes

- Use model's input dtype instead of hardcoded float32
  ([`1b7e0b9`](https://github.com/rm-hull/taxotag/commit/1b7e0b96b74a11882c6c3bb0d432ff39bb6bc835))

### Build System

- **deps**: Bump actions/download-artifact from 7 to 8
  ([#5](https://github.com/rm-hull/taxotag/pull/5),
  [`5e8bf17`](https://github.com/rm-hull/taxotag/commit/5e8bf17a786a91a9fb90b48a96336199d511b29a))

- **deps**: Bump actions/upload-artifact from 6 to 7
  ([#7](https://github.com/rm-hull/taxotag/pull/7),
  [`b12350a`](https://github.com/rm-hull/taxotag/commit/b12350a3afff446749ac63725b334e9e2c8fffff))

- **deps**: Bump astral-sh/setup-uv from 10.1.0 to 10.2.0
  ([#4](https://github.com/rm-hull/taxotag/pull/4),
  [`f83382b`](https://github.com/rm-hull/taxotag/commit/f83382b3bbd57eca93e9ba5a14a6d6f7ee3423b7))

- **deps**: Bump python-semantic-release/python-semantic-release
  ([#8](https://github.com/rm-hull/taxotag/pull/8),
  [`cae0917`](https://github.com/rm-hull/taxotag/commit/cae0917281e8cda547bde4d60b667a28d13dd256))

- **deps**: Update lockfile dependencies ([#10](https://github.com/rm-hull/taxotag/pull/10),
  [`17775f6`](https://github.com/rm-hull/taxotag/commit/17775f69826668ec52ac77deb6604aa9172c7114))

- **deps-dev**: Bump uv from 0.12.17 to 0.12.20 ([#9](https://github.com/rm-hull/taxotag/pull/9),
  [`96f830f`](https://github.com/rm-hull/taxotag/commit/96f830f1f5f1d3b53c20e5925bcd0ad4b96e8021))

- **deps-dev**: Bump uv from 0.9.17 to 0.12.17 ([#6](https://github.com/rm-hull/taxotag/pull/6),
  [`e41efed`](https://github.com/rm-hull/taxotag/commit/e41efed39efe3a1dccdc24f5a735a2d928e58709))

### Chores

- Conditionalize PR creation on model update
  ([`ec522a7`](https://github.com/rm-hull/taxotag/commit/ec522a7a2012680fdfbf0b03207b6d2028083b95))

- Update dependencies in uv.lock
  ([`baf8548`](https://github.com/rm-hull/taxotag/commit/baf854839bd8ed6e2f7f871cbef8975bf175e47d))


## v0.1.2 (2026-09-20)

### Bug Fixes

- Update model revision to v2.2.0 ([#3](https://github.com/rm-hull/taxotag/pull/3),
  [`b9d8ca6`](https://github.com/rm-hull/taxotag/commit/b9d8ca6029caa6e1b313a96a7011f292363ccf2c))

### Build System

- Add automated model revision updates
  ([`c2897fb`](https://github.com/rm-hull/taxotag/commit/c2897fb831d5516154811b4ea121ee250413e468))

- Update UV_VERSION in CI workflow
  ([`c0c9d22`](https://github.com/rm-hull/taxotag/commit/c0c9d229b778f9352596b15233256c5a093ee03f))

### Continuous Integration

- Configure automated semantic-release workflow
  ([`ef2af47`](https://github.com/rm-hull/taxotag/commit/ef2af476f142d1d29f262bee54017a98aaf60a82))

- Consolidate release jobs into CI workflow
  ([`e585d24`](https://github.com/rm-hull/taxotag/commit/e585d24bca8cbbdf0ca63ffba9da1ec1ab844455))

### Documentation

- Add AGENTS.md guide for AI assistants
  ([`f375e60`](https://github.com/rm-hull/taxotag/commit/f375e601b360351a85fa7a859d7c3d9ac0f4ac00))

- Add comprehensive library usage guide to README
  ([`749e266`](https://github.com/rm-hull/taxotag/commit/749e266fd55606fc3b38e989f385a319b5ec62d4))

- Link Hugging Face repo in README model asset description [skip ci]
  ([`afe77c0`](https://github.com/rm-hull/taxotag/commit/afe77c01e7532ed9cd9d52285d4a723c9d5f95b9))

### Testing

- Skip slow tests when runtime is missing
  ([`91e812f`](https://github.com/rm-hull/taxotag/commit/91e812ff437cebe71db9784d4bd8239a69901571))
