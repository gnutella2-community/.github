![Gnutella2 Community](https://raw.githubusercontent.com/gnutella2-community/.github/main/profile/assets/gnutella2.png)

Gnutella2 Community is an independent, unofficial home for three active **Gnutella2 (G2)** projects and an archive of older G2 and related peer-to-peer code kept for study. [Prev-I](https://github.com/Prev-I) is currently the sole organization owner and maintainer. Contributors are welcome.

This organization does not represent the Gnutella2 network, the original Shareaza project or the authors of the archived projects. It does not define an official G2 standard.

### Active projects

| Project | What it is |
| --- | --- |
| [Shareaza fork](https://github.com/gnutella2-community/Shareaza) | Unofficial, maintained Windows builds of Shareaza, the original G2 client |
| [gwc-edge](https://github.com/gnutella2-community/gwc-edge) | An open-source GWebCache for G2, with optional classic Gnutella support |
| [Gnutella2 Protocol Reference](https://github.com/gnutella2-community/gnutella2-spec) | A working draft that describes G2 packets, with the evidence for each claim. It covers every root packet that the G2 wiki lists, and claims no authority over any client. |

**Experiment:** [g2ctl](https://github.com/gnutella2-community/g2ctl) is a command-line tool, written in Blood, for studying how G2 packets are encoded. It is alpha software with no release, and it is not for use on the public network.

These projects take issues and pull requests, and help is welcome. To report a security problem in one of them, follow its `SECURITY.md`.

### The archive

The repositories below are read-only copies of older projects, kept so their code survives.

#### Where to start

| If you’re exploring… | Start with |
| --- | --- |
| How a client finds its first peers | [Beacon Cache](https://github.com/gnutella2-community/beaconcache), a PHP implementation of GWebCache |
| How a G2 leaf connects to hubs | [Sharelin](https://github.com/gnutella2-community/sharelin) for Linux and [Adagio](https://github.com/gnutella2-community/adagio) in Ada |
| How a G2 hub works | [g2cd](https://github.com/gnutella2-community/g2cd), a hub for Unix servers, in C |
| How multi-network clients are designed | [Envy](https://github.com/gnutella2-community/Envy) and [Quazaa](https://github.com/gnutella2-community/Quazaa), two projects inspired by Shareaza |
| How a client uses a network library | [Gnucleus](https://github.com/gnutella2-community/Gnucleus) and its [GnucDNA](https://github.com/gnutella2-community/GnucDNA) library |
| How Direct Connect differs from G2 | [DC++](https://github.com/gnutella2-community/dcplusplus), a Direct Connect client |

#### More from the archive

- **Shareaza’s descendants** — Follow [PeerProject](https://github.com/gnutella2-community/peerproject) through to [Envy](https://github.com/gnutella2-community/Envy). The [SVN mirror](https://github.com/gnutella2-community/peerproject-svn) preserves PeerProject’s complete Subversion history, 2008 to 2016.
- **G2 in Java** — Read [The Treehouse](https://github.com/gnutella2-community/thetreehouse), and the surviving fragment of [G2Wire](https://github.com/gnutella2-community/g2wire).
- **Peer discovery** — Compare [Cachechu](https://github.com/gnutella2-community/cachechu) for G2 with [PHPGnuCacheII](https://github.com/gnutella2-community/gwcii) for G1 and G2. Explore UDP host caching in [cpcd](https://github.com/gnutella2-community/cpcd).

#### Comparing implementations

When two clients handle the same packet differently, link to the exact lines in each revision. Include the packet name, direction and connection type. If you also ran a test, record the client versions and what you observed.

The archives accept no issues or pull requests: report what you find to the project that maintains the client or, for a difference in Gnutella2 behavior, open an issue in the [Gnutella2 Protocol Reference](https://github.com/gnutella2-community/gnutella2-spec). If a difference looks like a security problem, don’t post it publicly. Report it privately to the project that maintains the client or, if you can’t reach it, as the reference’s [security policy](https://github.com/gnutella2-community/gnutella2-spec/blob/main/SECURITY.md) describes.

The repositories in this archive are read-only copies. Credit remains with the original authors, and the original licenses apply.

The text of this page and its banner are © 2026 Gnutella2 Community, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[Browse all repositories →](https://github.com/orgs/gnutella2-community/repositories)
