# Sheng 12 GB baseline

The installed 5-second image came from the 12 GB output of
[run 51748932531](https://github.com/huixh-KUN/sheng-macos-2/actions/runs/51748932531)
with the menu timeout changed locally after packaging. This branch sets the
same timeout at source. A rebuild may produce different bytes.

- Board 5f4c6cc02a9e8c7616d0d56ffba5e57ffb1ca1ae
- Build workflow huixh-KUN/sheng-macos-2 5ccadc11d2762ee8544d7e26c12127ad57c83908
- UniXNU 4a9aab78c1f42c1819ad8e994da7743e4ad1e14a
- GopFramebuffer c24022f03d812b2d7637825fe3e91896d6bba100
- NativeMetal 13fdbead63070f54d7f0a95dfbbac80874fc1c81
- uefi-sheng f8cd5789f33614fabee0901fbb512b050efbaa58
- macOS 27.3 (26C5035r), 16K, native GPU, 210 GiB Data
- Installed boot SHA-256 fd8c3ca33203e9f5df61101e1d6dd60e748f36f4774160c1f246509b9d224059

Keep the original Data seed and private identifiers outside this repository.
Use Boot on existing installations. Initialization destroys the Data volume.
