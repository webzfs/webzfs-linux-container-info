# WebZFS in Docker/Podman/etc (Unsupported and Unapproved)

This repository holds container files for running [WebZFS](https://github.com/webzfs/webzfs) in Docker.

**Running WebZFS in a container is unsupported and unapproved.** I do not recommend it, I do not test it as part of WebZFS releases, and I do not consider it safe for production systems. This repository exists because people keep asking for it, and it gives that work a home outside the main project.

The supported way to run WebZFS is to install it directly on the host whose ZFS pools it manages. See the [WebZFS repository](https://github.com/webzfs/webzfs) for the installers.

## What "unsupported" and "unapproved" mean

- Nothing here is part of a WebZFS release, and nothing here is checked against new WebZFS versions. Any release can break it.
- Do not open container issues in the main WebZFS repository. They will be closed and pointed here.
- A bug seen in a container is not a WebZFS bug until it is reproduced on a host install.
- Nothing in this repository has been through a security review. The existence of this repository is not an endorsement of running WebZFS this way.
- Issues and pull requests in this repository are welcome, but I make no promise to answer, fix, or maintain anything here. This repo will be a 'best-effort' based on what time I have that's not spent on other projects. 

## Why WebZFS is not supported in a container

The reasoning below comes from three threads in the main project:

- [Pull request 278, "Add containerization"](https://github.com/webzfs/webzfs/pull/278#issuecomment-6646700227)
- [Issue 133](https://github.com/webzfs/webzfs/issues/133), which was moved to [Discussion 146](https://github.com/webzfs/webzfs/discussions/146)

### WebZFS is a single-host tool by design

WebZFS is intended to run on the machine whose ZFS pools it manages. That tight coupling is intentional. It keeps the architecture simple, the codebase auditable, and the attack surface small, which is what a one-person project worked on a few hours a week needs.

A container sits between WebZFS and the host it is supposed to administer. Every way of removing that seperation either hands the container the host's privileges or adds a second component on the host.

### A container that needs root defeats the purpose

The container setups for WebZFS that work today do so by running privileged. That is acceptable on a single personal system. It is not something I can present as a recommended path for production systems. If the container has to be given root access to the host in order to function, the isolation that was the reason for using a container is gone.

### Specific problems

1. **Persistence paths do not match.** WebZFS state is not stored in the Docker volume, so state does not line up with what a host install keeps and where it keeps it.
2. **It requires `privileged: true`.** That runs WebZFS as root. On a Linux host install it runs as an unprivileged user, so the container is less secure than the default.
3. **Scheduling does not work as intended.** SMART tests, scrubs, health checks, and Syncoid jobs depend on host scheduling services that are not available inside a container.
4. **PAM in a container is not PAM on the host.** WebZFS authenticates against host user accounts. Inside a container it authenticates against the container's PAM stack and the container's own account files, so host users do not exist unless they are created again. Do not bind-mount the host account files into the container to get around this.
5. **Dataset mounts and host filesystem operations can fail or behave differently**, because the container has its own mount namespace.
6. **It exposes a root-run service with a shell over the network.** WebZFS includes a terminal. In a privileged container that terminal is a root shell.
7. **It makes the service available to the entire network.** A host install binds to localhost by default and is reached over SSH port forwarding. A published container port is reachable by anything that can reach the host.

### An unprivileged container cannot do the job

A fully unprivileged container cannot run WebZFS as a host-wide ZFS administration tool, on Proxmox or on any other Linux host. Two things stop it: visibility and authority.

- Passing `/dev/zfs` and disk device nodes into the container can make pools and disks visible. It does not grant authority. Root inside a user namespace is not root in the host's initial user namespace, so host-wide pool administration is not something the container can perform.
- Granting that authority means giving the container root or host capabilities, at which point it is no longer unprivileged.
- Without privileged access, system service status and `journalctl` do not work properly.
- OpenZFS 2.2 and later can delegate a dataset subtree into a user namespace with `zfs zone`. That lets a container manage its own delegated subtree. It does not let a container administer the host's pools, disks, imports, replication, SMART data, services, or journal.

### A host agent is a different project

The other common request is a split deployment: the web UI in a container and a small agent on the host. That requires a network protocol, an agent daemon, authentication between the two, and a set of failure modes that do not exist today. An architecture like that has to be designed in from the start, and avoiding it was one of the core design decisions of WebZFS.

### Cross-platform support comes first

WebZFS targets Linux, FreeBSD, and NetBSD. Making it work properly in a Linux container would need structural changes, and those changes would make cross-platform support much harder. I try to avoid work that is only usable on one operating system.

### Merging is approval

Although surprising to me when I found out, WebZFS does have enterprise users. Merging a Dockerfile into the main repository is, at the very least, tacit approval of others running it. I will not merge one that is not properly secure. Proper container support that maintains cross platform builds would a large project, and it would need to be done very carefully. 

## If you insist

By using anything in this repository you accept the following:

- The container runs as root with privileged access to the host. A compromise of WebZFS is a compromise of the host.
- Publishing the port puts a root-level service on your network. Bind it to localhost and use SSH port forwarding, or put it behind something you trust.
- Authentication uses accounts inside the container, not host accounts.
- Scheduled SMART tests, scrubs, health checks, and Syncoid jobs should be assumed not to work.
- Disks must be passed to the container one by one for SMART data to be visible. Check each device before you pass it through.
- State may not survive rebuilding the container.

This is suitable, at most, for a personal system where you understand and accept all of the above. It is not suitable for production.

## What I recommend instead

Install WebZFS directly on the host. On Proxmox this works. Two notes for Proxmox users:

- Proxmox ships without `sudo`, and WebZFS needs it. Install it with `apt install sudo`.
- WebZFS installs to `/opt/webzfs`. You can create that path as a dataset and snapshot it, so that Proxmox updates and maintenance do not remove it.

If you have already added every device, capability, and mount the container needs by hand, there is very little isolation left, and the host install is the simpler and safer choice.

## Credits

The container files here build on work shared by the community in [Discussion 188](https://github.com/webzfs/webzfs/discussions/188) and [pull request 278](https://github.com/webzfs/webzfs/pull/278). Thank you to the people who took the time to get it running.
