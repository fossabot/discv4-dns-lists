# discv4-dns-lists
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Falialobidm%2Fdiscv4-dns-lists.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Falialobidm%2Fdiscv4-dns-lists?ref=badge_shield)


This repository contains [EIP-1459][EIP-1459] node lists built by the go-ethereum devp2p
tool. These lists are published to the ethdisco.net DNS name.

The nodes in the lists are found by crawling the Ethereum node discovery DHT. The entire
output of the crawl is available in the `all.json` file. We create lists for specific
blockchain networks by filtering `all.json` according to the ["eth" ENR entry value][eth-entry]
provided by each node.

If you want your node in the list, simply run your client and make sure it is reachable
through discovery. The crawler will pick it up and sort it into the right list
automatically.

[EIP-1459]: https://eips.ethereum.org/EIPS/eip-1459
[eth-entry]: https://github.com/ethereum/devp2p/blob/master/enr-entries/eth.md


## License
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Falialobidm%2Fdiscv4-dns-lists.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Falialobidm%2Fdiscv4-dns-lists?ref=badge_large)