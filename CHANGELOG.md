# CHANGELOG

<!-- version list -->

## v1.6.7 (2027-01-01)

### Bug Fixes

- **deps**: Monthly nixpkgs flake.lock update (2027-01-01)
  ([`c68d0a9`](https://github.com/bartei/nixos-cloud-images/commit/c68d0a9ffd3b2326f26148eb3cf8cfd20aca5463))


## v1.6.6 (2026-12-01)

### Bug Fixes

- **deps**: Monthly nixpkgs flake.lock update (2026-12-01)
  ([`42020ac`](https://github.com/bartei/nixos-cloud-images/commit/42020ace7640c6394610923fad72d9474e52e093))


## v1.6.5 (2026-11-01)

### Bug Fixes

- **deps**: Monthly nixpkgs flake.lock update (2026-11-01)
  ([`de8a579`](https://github.com/bartei/nixos-cloud-images/commit/de8a57969cb4901f6b4d5f77542332aac507817b))

### Continuous Integration

- Make GitHub the single writer to main and mirror main + tags to Forgejo
  ([`4a51019`](https://github.com/bartei/nixos-cloud-images/commit/4a5101934f0aea734f3aaf854a6fed790eb3d9cf))

### Documentation

- Forgejo build of v1.6.4 published to the image server
  ([`b7be298`](https://github.com/bartei/nixos-cloud-images/commit/b7be298eeb2f3019a44e37eccd34df24ce2c076b))

- List stable latest-release download links for every image
  ([`e1d6d01`](https://github.com/bartei/nixos-cloud-images/commit/e1d6d016df5ab4722ec78aa46f4f3be840dc036b))

- Record Forgejo sync and deploy key setup in todo
  ([`365011e`](https://github.com/bartei/nixos-cloud-images/commit/365011ee25b2676cd148565b16c9d7ded41687b4))


## v1.6.4 (2026-10-19)

### Bug Fixes

- **deps**: Monthly nixpkgs flake.lock update (2026-10-19)
  ([`cc78ca4`](https://github.com/bartei/nixos-cloud-images/commit/cc78ca459a64d0fd77d109882bc06baf473cb7ee))

### Continuous Integration

- Keep the monthly flake update going when one flake fails
  ([`4c3418c`](https://github.com/bartei/nixos-cloud-images/commit/4c3418cea4ba0782896716edbd52ad42620ae7a3))

### Documentation

- Record first successful GitHub release in todo
  ([`283c2b8`](https://github.com/bartei/nixos-cloud-images/commit/283c2b8b379654ff21e9bd69a06d37a6e9ab18f7))


## v1.6.3 (2026-10-19)

### Bug Fixes

- **ci**: Run image builds when the scheduled update job is skipped
  ([`43d62f1`](https://github.com/bartei/nixos-cloud-images/commit/43d62f194104ff0e224052d711ac7bab43da7cc9))


## v1.6.2 (2026-10-19)

### Bug Fixes

- Remove baked-in ssh keys and default user from ami and lxc images
  ([`f0a1e0b`](https://github.com/bartei/nixos-cloud-images/commit/f0a1e0b69d0935c94457a7f4b498d7c9e57f2ed8))

### Continuous Integration

- Add GitHub release pipeline and monthly nixpkgs update workflows
  ([`d9eab22`](https://github.com/bartei/nixos-cloud-images/commit/d9eab2271d9e4a0a09c590104a6284e518945f61))

### Documentation

- Add README, GPL-3.0-or-later LICENSE and CONTRIBUTING
  ([`8c380ad`](https://github.com/bartei/nixos-cloud-images/commit/8c380adaa354dc5e383646a7fcd72d79f3400d0d))


## v1.6.1 (2026-05-30)

### Bug Fixes

- Publish ami -latest symlink under /data/ami instead of cloud-images
  ([`09e8b85`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/09e8b8524d0c85d0f1fd5b947322cdc7e9edfd56))


## v1.6.0 (2026-05-30)

### Features

- Restructure images into vm/ami/lxc trees and add awscli2 to ami
  ([`3ec3638`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/3ec36384e03d5e3ebbdcae3298687ba0a7d18630))


## v1.5.0 (2026-05-30)

### Features

- Build and publish lxc templates to cloud-images lxc-templates
  ([`2d086f4`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/2d086f4894c895bd30593fe3a751300de679e27a))


## v1.4.1 (2026-05-30)

### Bug Fixes

- Cleanup unnecessary cicd
  ([`322a61a`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/322a61a384bc834a2d8ee0317af5c7476dacdf68))


## v1.4.0 (2026-05-30)

### Features

- Add nixos-26.05 release target and build matrix entry
  ([`078e070`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/078e070e9567ba94270c2f7f30b884373c58754d))


## v1.3.0 (2026-05-30)

### Features

- Drop nixos-24.11 and build version-correct ami via native image framework
  ([`bf524fe`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/bf524fea3b186804af6830aed6b7f53f27827f53))


## v1.2.1 (2026-05-29)

### Bug Fixes

- Rm read-only dated vhd before scp so ami publish can overwrite
  ([`050f2db`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/050f2db5bef96a12a5d579604d6e1354f46f9f69))


## v1.2.0 (2026-05-29)

### Continuous Integration

- Add manual ssh-test workflow to diagnose key authentication
  ([`3e6b054`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/3e6b05416619681a4ab21c775f02070b01186e9c))

### Features

- Add nixos-25.11 release target and build matrix entry
  ([`9d43821`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/9d4382176982304f4cca4129529f3bc1370e7c5a))


## v1.1.3 (2026-05-29)

### Bug Fixes

- Mock commit
  ([`4107ad0`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/4107ad04a03e07be0ac6c609819e374a92ab431f))

### Build System

- Relock flakes against release branches to stop per-build relocking
  ([`33d88a9`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/33d88a9bc82184e3978b694fdcabb919355b0b7a))

### Continuous Integration

- Add manual workflow_dispatch trigger to release
  ([`df74316`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/df743161f4be0fcedf042a9817b8533f49152506))


## v1.1.2 (2026-05-29)

### Bug Fixes

- Split nixos versions into per-version folders and pass ci ssh key via env
  ([`c98b453`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/c98b453dc07239eb01455a5acd962906a69bb895))


## v1.1.1 (2026-05-29)

### Bug Fixes

- Use absolute SSH paths in build workflow
  ([`7bf40c3`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/7bf40c38aba51ce3ef2c9a1e47f629800e78f385))


## v1.1.0 (2026-05-29)

### Features

- Migrate CI/CD to Forgejo Actions
  ([`e2cec74`](https://forge.provvedo.com/provvedo/nixos-cloud-image/commit/e2cec7483d5a987884ac473e9a784fc34ab55f62))


## v1.0.32 (2025-12-08)

### Bug Fixes

- Wrong config name for 25.05
  ([`d44bafe`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/d44bafeed8b7efe46ce38efd957532bb814ef001))


## v1.0.31 (2025-12-08)

### Bug Fixes

- Add 25.05
  ([`11d5fcd`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/11d5fcd199502a8353e88b4eb864ce21973f5793))


## v1.0.30 (2025-08-17)

### Bug Fixes

- Manual update
  ([`c31e071`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/c31e071e268947bc1bad697211a011dc349a83e2))


## v1.0.29 (2025-08-12)

### Bug Fixes

- Add ami build
  ([`fd9bd0c`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/fd9bd0cad3adf99f5486e3f437d3c6b78892be25))

- Add proper name for the nixos release
  ([`f021f00`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/f021f00adcda899448a3aed2e25223621ac89444))


## v1.0.28 (2025-08-12)

### Bug Fixes

- Ssh connection 3
  ([`b4a9599`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/b4a9599f6c2cd7ff64903c324027cb4c685c6c30))


## v1.0.27 (2025-08-12)

### Bug Fixes

- Ssh connection 2
  ([`7aff356`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/7aff3560e0bd686bb876b0933b8c21e6ffc6d0fa))


## v1.0.26 (2025-08-12)

### Bug Fixes

- Ssh connection
  ([`fef92d7`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/fef92d77904ba2d6ad3c5387fb166b383ee45462))

### Testing

- Ssh connection
  ([`0f23a7c`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/0f23a7cfc0897021a8b8ee028e837a1b5e712a4b))

- Ssh connection
  ([`15b1b8b`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/15b1b8b6133facd60353ea5eb99978c588a573c7))


## v1.0.25 (2025-08-12)

### Bug Fixes

- Test new runner
  ([`46ae30b`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/46ae30bde7f879e4f068ceb0fbb21dd96ac201f3))


## v1.0.24 (2025-08-12)

### Bug Fixes

- Add tag for build
  ([`ea55779`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/ea55779080943f380450ba9fd5b8a1bd88a915c8))


## v1.0.23 (2025-08-12)

### Bug Fixes

- Test upload to cloud-images server 4
  ([`31e1de3`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/31e1de3718d75f9eb5c611d899122add946e81a7))


## v1.0.22 (2025-08-12)

### Bug Fixes

- Test upload to cloud-images server 3
  ([`54539cb`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/54539cbf7d8ae10ac94a77302d98fb2292662493))


## v1.0.21 (2025-08-12)

### Bug Fixes

- Test upload to cloud-images server
  ([`ba40e8b`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/ba40e8b4fcc100747eaaeb7564d29a1900c309ef))

- Test upload to cloud-images server 2
  ([`c302480`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/c302480097b518af3618f0450f9e2bd0ca11c95e))

### Chores

- Cleanup
  ([`5cee716`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/5cee716c55f4be5ecb08e16e473072f96238acdc))


## v1.0.20 (2025-08-12)

### Bug Fixes

- Add more printenv
  ([`9024f72`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/9024f721dadab830e24778dbe33b12c840963cb0))


## v1.0.19 (2025-08-12)

### Bug Fixes

- Print environment
  ([`8b8e810`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/8b8e8106e938aac2a2da3c25339e23fd8d8c779e))


## v1.0.18 (2025-08-12)

### Bug Fixes

- Test if we got the keys
  ([`c272234`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/c2722342fe04bb76fe7783b4382bd1237281f645))


## v1.0.17 (2025-08-12)

### Bug Fixes

- Test if we got the keys
  ([`1bb2a73`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/1bb2a73f64e89166c85de406c38f370d82cea1f3))


## v1.0.16 (2025-08-12)

### Bug Fixes

- Test the generation of a new image
  ([`2820089`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/2820089dca896acad72d4df123937d4aec33a28b))


## v1.0.15 (2025-08-12)

### Bug Fixes

- Test build step only for tags
  ([`d7c4c92`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/d7c4c920cd0b239eee1095ae733b1f0080e0fc1f))


## v1.0.14 (2025-08-12)

### Bug Fixes

- Skip for changes to CHANGELOG.md
  ([`d4a796c`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/d4a796c3b8d29b1aa0f4f858a104219ace04cc31))


## v1.0.13 (2025-08-12)

### Bug Fixes

- Workflow rules
  ([`4b1940e`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/4b1940ebb1554e4e541ced4434bb0a97080c99de))

- Workflow rules
  ([`187ed85`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/187ed854f36673f7ec2cd1bf4772ab84a0c68d2d))


## v1.0.12 (2025-08-12)

### Bug Fixes

- Workflow rules
  ([`cd09175`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/cd09175f23d124c3948c4e7914d72a7dbd465b24))


## v1.0.11 (2025-08-12)

### Bug Fixes

- Workflow rules
  ([`2bdf00a`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/2bdf00a1cec8536de3c24315cfbab26141aa1e72))


## v1.0.10 (2025-08-12)

### Bug Fixes

- Test semantic release updates
  ([`92d7efd`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/92d7efd9549c4a882b9e5bf7eb37f5b558429843))

- Test semantic release updates
  ([`e235ac5`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/e235ac5291334839d1c1a95e9eeeabb5ae1b3d6a))

- Test semantic release updates 3
  ([`3b2e1cc`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/3b2e1cc04ecee845dfc984ae2203c6446a92af34))

- Test semantic release updates 3
  ([`c77ada7`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/c77ada72e82679c729838d3acb6c0b337aeb29e7))

- Test semantic release updates 4
  ([`b2baff3`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/b2baff34508b902efca493985b1a052bada2767f))

- Test semantic release updates 5
  ([`13fdfe3`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/13fdfe360218ea6f1a49f4496af9ec519201576b))

- Test semantic release updates 6
  ([`c2d3f67`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/c2d3f67982d23f70ab8c403006d37c90581d52d7))

- Test semantic release updates 7
  ([`e4b1d65`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/e4b1d65271476690dba1242606ff74c4eda5fa50))


## v1.0.9 (2025-03-18)

### Bug Fixes

- Single step release with artifacts
  ([`d21d284`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/d21d284c5e293fd836de354b23ee894b57166bd5))

- Single step release with artifacts
  ([`8cbbbdd`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/8cbbbdddf15afc724900820c65298efb83174140))

- Single step release with artifacts
  ([`9aea621`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/9aea6217d8458a204c30e76a8b929ec4ea618fd1))


## v1.0.8 (2025-03-17)

### Bug Fixes

- Test release with artifacts
  ([`c0c1097`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/c0c109785302ce1f7b0e674674a9a7144df69c4e))


## v1.0.7 (2025-03-17)

### Bug Fixes

- More fiddling for the output artifact
  ([`369f7d8`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/369f7d873bb88d9f69932ac83e1344aa9e9371ed))


## v1.0.6 (2025-03-16)

### Bug Fixes

- More fiddling for the output artifact
  ([`b3994e7`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/b3994e7827aeff2238549e1da1ef4f5769477e63))


## v1.0.5 (2025-03-16)

### Bug Fixes

- Output folder
  ([`a3a80cf`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/a3a80cffc6aa610f1e4cb0c848fc63e3c02b294f))


## v1.0.4 (2025-03-16)

### Bug Fixes

- Output naming
  ([`edecad5`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/edecad5f058b33140ebff157d1dc72e47c2f5cda))

- Typo in nix command
  ([`394c1c3`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/394c1c37a867d28bf5977757adfb67e1c73f998f))


## v1.0.3 (2025-03-16)

### Bug Fixes

- Lxc output
  ([`725419d`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/725419d7fd05e4972ac82d05ea755d30bacc8b2e))


## v1.0.2 (2025-03-16)

### Bug Fixes

- Add conditions for nix
  ([`f7aee99`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/f7aee99006c5cd1091369f6c13f2888068b775b1))


## v1.0.1 (2025-03-16)

### Bug Fixes

- Add conditions for nix
  ([`66b0b07`](https://gitlab.provvedo.com/provvedo/nixos-cloud-image/-/commit/66b0b0700a9dbd4d171420f925dc683eb3667136))


## v1.0.0 (2025-03-16)

- Initial Release
