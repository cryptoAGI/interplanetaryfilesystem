# Explanation: the interplanetaryfilesystem archive, read from its timestamps

> *IPFS development archive*
>
> Source: [github.com/interplanetaryfilesystem](https://github.com/interplanetaryfilesystem) ·
> Map: [REPOMAP.md](REPOMAP.md) · Back to [README](README.md)

`github.com/interplanetaryfilesystem` holds 77 public repositories: 2 of its own and 75 forks. This
document reads what the forks were, and when they came. All dates are UTC creation dates of the copy
here, from the GitHub API snapshot of 2026-12-12 in [data/](data/).

## 1. What it is

Where [bankonme](https://github.com/cryptoAGI/bankonme) (2014–2022) gathered the parts of a cryptocurrency
operating system, this organization gathers the parts of the **distributed web** that came next:
content-addressed storage (IPFS, IPLD), the networking beneath it (libp2p), the services that pin and
serve it (NFT.Storage, web3.storage), the chains that pay for it (Filecoin) and that store it for good
(ar.io on Arweave), and the dApps, names and browsers that use it.

The most-forked sources are [ipfs](https://github.com/ipfs) (12 repositories) and
[nftstorage](https://github.com/nftstorage) (11).

## 2. Its own lineage

Six repositories tie the archive to the DeltaVerse and PYTHAI estate:

| Repository | Forked from | Created |
|---|---|---|
| [deltasearch](https://github.com/interplanetaryfilesystem/deltasearch) | [deltav-deltaverse/deltasearch](https://github.com/deltav-deltaverse/deltasearch): a search engine for IPFS | 2022-06-07 |
| [persssist](https://github.com/interplanetaryfilesystem/persssist) | [THRUSTDeltaV/persssist](https://github.com/THRUSTDeltaV/persssist): decentralized storage | 2022-06-07 |
| [lightspeed](https://github.com/interplanetaryfilesystem/lightspeed) | original: "lightspeed using light.js DeltaVerse at the speed of light" | 2022-07-09 |
| [agregore-browser](https://github.com/interplanetaryfilesystem/agregore-browser) | [parsec-wallet/agregore-browser](https://github.com/parsec-wallet/agregore-browser): a browser for the distributed web | 2022-09-02 |
| [.github](https://github.com/interplanetaryfilesystem/.github) | original: the organization profile | 2023-07-29 |
| [deltaverse](https://github.com/interplanetaryfilesystem/deltaverse) | [BANKONPYTHAI/tauri-workflow-template](https://github.com/BANKONPYTHAI/tauri-workflow-template): "deltaverse platform delivery architecture" | 2025-07-08 |

## 3. How it grew

| Date | What arrived |
|---|---|
| **2022-06-07** | Organization created at 05:51; first repositories two minutes later. **11 that day**: the IPFS project itself (team-mgmt, community, ipfs-desktop, ipfs-docs, ipfs-blog, ipfs-website, ipld-explorer-components), libp2p (specs, go-libp2p-relay-daemon), and the first two of its own lineage, deltasearch and persssist |
| 2022-06 | 14 in the month, with Unstoppable Domains' IPFS companion and resolution extension (06-10) |
| **2022-07** | **The busiest month, 19.** web3.storage and ipfs-car (07-24); four dApps on IPFS: ghostshare, interform, polydocs and a Lit integration (07-28); the whole **NFT.Storage** family in one day (07-31, 9 repositories); lightspeed (07-09) |
| 2022-09 | 9: LearnWeb3's IPFS courses, ENS, The Graph, web3.js, agregore-browser |
| 2022-11 | 7: IPLD in Go and JavaScript, MetaMask's IPFS work, the Internet Computer |
| 2023 | 13: Filecoin's lotus and FVM (01-20), Sign-In With Web3, Merkle trees, npm-on-IPFS, web-llm (12-15) |
| 2024 | 5: indexvm, an IPFS Linux service, two deploy tools, helia (the JavaScript IPFS) |
| 2025 | 2: torrent-paradise (04-02), deltaverse (07-08) |
| **2026-10-15** | ar.io's wayfinder and ar-io-sdk: the permaweb joins the archive |

By year: 2022 **55** · 2023 13 · 2024 5 · 2025 2 · 2026 2.

## 4. What has changed upstream

- **13 forks point to projects that have since been archived** upstream, read-only now: among them
  [js-ipfs-examples](https://github.com/ipfs-examples/js-ipfs-examples), [web3.js](https://github.com/web3/web3.js),
  [js-ipld](https://github.com/ipld/js-ipld), [npm-on-ipfs](https://github.com/ipfs-shipyard/npm-on-ipfs) and
  [nftup](https://github.com/nftstorage/nftup). All 13 are tagged *archived* in [REPOMAP.md](REPOMAP.md).
- **No upstream has been deleted**, unlike bankonme's 58.

## 5. A snapshot of an active archive

Unlike bankonme, this organization is **active**: repositories were still being added in October 2026.
The map is a snapshot of 2026-12-12 and will drift. It is rebuilt with
[repomapper](https://github.com/cryptoAGI/repomapper): `repomapper fetch interplanetaryfilesystem`, then
`repomapper build`. Categories come from the exact lists in [repomapper.json](repomapper.json). Only public
repositories are mapped.

---

[↑ Back to README](README.md) · [Repository map](REPOMAP.md) · [github.com/interplanetaryfilesystem](https://github.com/interplanetaryfilesystem) · [repomapper](https://github.com/cryptoAGI/repomapper)
