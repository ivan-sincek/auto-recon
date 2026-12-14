# Auto Recon

A custom-built OSINT framework, which is designed to streamline and automate various reconnaissance tasks and more. Work in progress...

This tool requires significant setup and configuration.

Tested on Kali Linux v2026.1 (64-bit).

The following information is collected:

* [TXT files](https://github.com/ivan-sincek/auto-recon/blob/main/src/auto_recon/utils/config.py#L32)
* [JSON files](https://github.com/ivan-sincek/auto-recon/blob/main/src/auto_recon/utils/config.py#L93)

The list of tools used can be found [here](https://github.com/ivan-sincek/auto-recon/blob/main/src/auto_recon/utils/config.py#L159).

## Table of Contents

* [How to Install](#how-to-install)
	* [Build and Install From the Source](#build-and-install-from-the-source)
	* [Build and Install From the Dockerfile](#build-and-install-from-the-dockerfile)
* [How to Run](#how-to-run)
	* [Standalone Run](#standalone-run)
	* [Docker Run](#docker-run)
* [Usage](#usage)
* [Images](#images)

## How to Install

### Build and Install From the Source

```bash
git clone https://github.com/ivan-sincek/auto-recon && cd auto-recon

python3 -m pip install --upgrade build

python3 -m build

python3 -m pip install dist/auto_recon-1.2.0-py3-none-any.whl
```

The required tools must be installed separately, check the [Dockerfile](https://github.com/ivan-sincek/auto-recon/blob/main/Dockerfile) for the full list and versions.

### Build and Install From the Dockerfile

```bash
git clone https://github.com/ivan-sincek/auto-recon && cd auto-recon

docker build --no-cache -t auto-recon:1.2.0 .
```

The image includes all the required tools.

## How to Run

### Standalone Run

```bash
auto-recon -d example.com -o results

auto-recon -d example.com -o results -s subdomains.txt -r resolvers.txt -w wordlist.txt
```

### Docker Run

```bash
mkdir workdir # move all your wordlists here

docker run --rm -it --user "$(id -u):$(id -g)" -v "auto-recon-home:/home/auto-recon" -v "./workdir:/home/auto-recon/workdir" auto-recon:1.2.0 -d example.com -o results

docker run --rm -it --user "$(id -u):$(id -g)" -v "auto-recon-home:/home/auto-recon" -v "./workdir:/home/auto-recon/workdir" auto-recon:1.2.0 -d example.com -o results -s subdomains.txt -r resolvers.txt -w wordlist.txt
```

* `--user` runs the container as your user, so it can read your wordlists and you own the results.
* `auto-recon-home` is the container's home directory, stored as a volume. It keeps the configuration files and API keys of individual tools between runs.
* `workdir` is the container's working directory. File paths are relative to it, and the results are saved to `workdir/results`.
* Do not mount a host directory over `/home/auto-recon`. It hides the configuration files and templates of individual tools.

To debug or add API keys for individual tools, open a shell inside the container:

```bash
docker run --rm -it --user "$(id -u):$(id -g)" -v "auto-recon-home:/home/auto-recon" --entrypoint bash auto-recon:1.2.0
```

To reset changes inside `/home/auto-recon`, run:

```bash
docker volume rm auto-recon-home
```

## Usage

```fundamental
Auto Recon v1.2.0 ( github.com/ivan-sincek/auto-recon )

Usage:   auto-recon -d domain      -o out     [-s subdomains    ] [-r resolvers    ] [-w wordlist    ]
Example: auto-recon -d example.com -o results [-s subdomains.txt] [-r resolvers.txt] [-w wordlist.txt]

DESCRIPTION
	Not another auto-reconnaissance framework
DOMAIN
	Fully qualified domain name to search
	-d, --domain = example.com | etc.
EXCLUSIONS
	File containing [wildcard] domains, subdomains, and IPs to exclude from the scope
	If restoring a session, the exclusions file from the output directory has priority over the specified file
	-e, --exclusions = exclusions.txt | etc.
NO FILTERING
	Do not limit the scope to the FQDN
	Exclusions are still being respected
	-nf, --no-filtering
SUBDOMAINS
	File containing subdomains to brute force DNS records
	-s, --subdomains = subdomains.txt | etc.
RESOLVERS
	File containing trusted DNS resolvers to resolve DNS records
	-r, --resolvers = resolvers.txt | etc.
WORDLIST
	Wordlist to brute force URL paths
	-w, --wordlist = wordlist.txt | etc.
COLLABORATOR
	Collaborator URL
	-c, --collaborator = https://xyz.interact.sh | https://xyz.burpcollaborator.net | etc.
THREADS
	Number of parallel tools to run per stage
	Default: 5
	-th, --threads = 10 | etc.
OUT
	Output directory
	-o, --out = results | etc.
RESTORE SESSION
	Restore the session from the last breakpoint
	-rs, --restore-session
```

## Images

<p align="center"><img src="https://github.com/ivan-sincek/auto-recon/blob/main/img/runtime.png" alt="Runtime"></p>

<p align="center">Figure 1 - Runtime</p>

<p align="center"><img src="https://github.com/ivan-sincek/auto-recon/blob/main/img/collected_results.png" alt="Collected Results"></p>

<p align="center">Figure 2 - Collected Results</p>

<p align="center"><img src="https://github.com/ivan-sincek/auto-recon/blob/main/img/specific_results_example.png" alt="Specific Results Example"></p>

<p align="center">Figure 3 - Specific Results Example</p>
