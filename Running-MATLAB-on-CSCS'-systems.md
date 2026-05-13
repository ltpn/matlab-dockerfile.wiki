This repo contains a modified version of MATLAB's standard container that includes typical dependencies used in MATLAB jobs at LTPN.

The main purpose of having this container built via CI is to simplify running MATLAB workflows at CSCS, as they don't natively provide a MATLAB installation. Therefore, the easiest way to get started is via containers.

**Note:** only the two most recent versions of MATLAB are supported here. Older versions' containers may still be available, but will receive no updates. In addition, only `amd64` systems (such as `Eiger`) are supported; MATLAB is in fact [not available](https://www.mathworks.com/support/requirements/matlab-linux.html) for Linux `arm64` platforms (such as `Daint`).

# Standard configuration

## 1. Podman configuration
Alps supercomputers at CSCS use [Podman](https://podman.io), as well as NVIDIA [Enroot](https://github.com/NVIDIA/enroot)+[Pyxis](https://github.com/NVIDIA/pyxis) for Slurm integration. While not strictly necessary for this use case, let's first configure Podman by [creating a storage configuration file](https://docs.cscs.ch/build-install/containers/):
``` bash
mkdir -p "$HOME/.config/containers" && cat > "$HOME/.config/containers/storage.conf" <<'EOF'
[storage]
driver = "overlay"
runroot = "/dev/shm/$USER/runroot"
graphroot = "/dev/shm/$USER/root"
EOF
```
You only need to **do this once**.

## 2. Create a MATLAB environment
Next, we have to [create an Environment Definition File (EDF)](https://docs.cscs.ch/software/container-engine/) for the MATLAB container we want to run. While not strictly necessary, as these options can be passed to Slurm via the command line, this significantly simplifies job runs and environment managing. For example, with our own MATLAB image:
``` bash
mkdir -p "$HOME/.edf" && cat > "$HOME/.edf/matlab-r2026a.toml" <<'EOF'
image = "ghcr.io/ltpn/matlab:r2026a"
mounts = ["${SCRATCH}:${SCRATCH}", "${STORE}:${STORE}", "${HOME}:${HOME}"]
workdir = "${HOME}"
EOF
```
The environment above will let you run in an Ubuntu-based container with a MATLAB installation, with CSCS' `$HOME`, `$STORE`, and `$SCRATCH` available in the container at the usual locations.

Again, you only need to **do this once** or whenever you want to update the environment or create a new one (for example, if you want to use multiple versions of MATLAB).

## 3. Login into MATLAB
Run
```bash
srun --partition=debug --environment=matlab-r2026a --pty matlab -licmode onlinelicensing -batch "exit"
```
It will likely take quite some time before you're presented with instructions on how to login to MATLAB to retrieve your license.

<details>
<summary>Example output</summary>

```console
Please enter your MathWorks Account email address and press Enter: xxxxxxxx
You need a one-time password to sign in. To get a one-time password, follow these steps:
	1. Go to https://www.mathworks.com/mwa/otp
	2. Enter your MathWorks Account email address.
	3. Copy the generated one-time password.
	4. Return here and enter the password.
Enter the one-time password:
xxxxxx
```

</details>

If you want to start using MATLAB right away, you can remove the `-batch "exit"` command, which would otherwise be immediately executed after logging in.

You only need to **do this once** or whenever you have to renew your license. Your license information will be saved in `$HOME`, so it's persistent across different clusters and nodes.

If you have issues with the login process, try first to reset your MathWorks environment:
```bash
rm -rf ~/.MathWorks ~/.matlab ~/.MATLABConnector
```

## 4. Running your MATLAB jobs
This step assumes you've completed steps 1 to 3 once. If you did so, you can just refer to this section alone when you want to run MATLAB jobs.

Assuming an environment configured as in the previous steps, and a non-interactive MATLAB script called `~/my-job/runme.m`, you can run it via
```bash
srun --environment=matlab-r2026a matlab -licmode onlinelicensing -batch "run('~/my-job/runme.m');"
```
You should adjust the options above accordingly, to specify e.g. constraints, wall time, resources, accounts, etc.

If you want to run `runme.m` from `~/my-job/`, you can add the following `srun` option:
```bash
--container-workdir=~/my-job/
```

You can use these commands in `#SBATCH` job scripts as well, although CSCS discourages the practice due to [several unexpected behaviors](https://docs.cscs.ch/software/container-engine/known-issue/#why-environment-as-sbatch-is-discouraged).

# Multi-job configuration

Unfortunately, the configuration above doesn't work if you run concurrent MATLAB jobs on different nodes. According to MathWorks support, in fact, the MathWorks Service Host in `${HOME}/.MathWorks/ServiceHost` is host-specific; so if we mount the same `${HOME}` on all the nodes, this creates conflicts.

The solution is to run the container as the internal `matlab` user, with its own home folder in `/home/matlab` instead of `/users/${USER}`, and store the login information there in a persistent way in order to avoid logging in every time. For this, we have to modify the pre-built image and store our login information.

## 1. Podman configuration
Same as [before](#1-podman-configuration).

## 2. Import the MATLAB image and login

First, get an interactive shell on a compute node:
```bash
srun --partition=debug --pty bash
```

Once in a shell, import the image and start a new `matlab-login` container to activate MATLAB:
```bash
IMAGE="$SCRATCH/.edf_imagestore/ghcr.io+ltpn+matlab+r2026a.x86_64.sqsh"
enroot import -o ${IMAGE} docker://ghcr.io/ltpn/matlab:r2026a
enroot create -n matlab-login ${IMAGE}
cat > /tmp/enroot-no-entrypoint.sh <<'EOF'
#ENROOT_REMAP_ROOT=y
#ENROOT_ALLOW_SUPERUSER=y
#ENROOT_ROOTFS_WRITABLE=y
rc() { exec "$@"; }
EOF
enroot start --conf /tmp/enroot-no-entrypoint.sh matlab-login sudo -i -u matlab matlab -licmode onlinelicensing -batch "exit"
```

Now that you're back on the compute node, export the logged-in image:
```bash
enroot export -o ${IMAGE%.x86_64.sqsh}+licensed.x86_64.sqsh matlab-login
exit
```

## 3. Create a MATLAB environment

We then have to modify the [standard EDF](#2-create-a-matlab-environment) as follows:
```bash
mkdir -p "$HOME/.edf" && cat > "$HOME/.edf/matlab-r2026a-licensed.toml" <<'EOF'
image = "${SCRATCH}/.edf_imagestore/ghcr.io+ltpn+matlab+r2026a+licensed.x86_64.sqsh"
mounts = ["${SCRATCH}:${SCRATCH}", "${STORE}:${STORE}", "${HOME}:${HOME}"]
workdir = "${HOME}"
EOF
```

## 4. Running your MATLAB jobs

Finally, you can get an interactive shell in the environment above via (note the repeated `matlab`)
```bash
srun --partition=debug --environment=matlab-r2026a-licensed --container-remap-root --pty sudo -i -u matlab matlab -licmode onlinelicensing
```
without the need for another login.

**Caveat:** `${USER}` is now `matlab` and `${HOME}` and `~` point to `/home/matlab`, as well as the starting directory. You can still access your CSCS home at `/users/<your-cscs-username>`, though. If you rely on these variables in your batch jobs, you can use
```bash
matlab -licmode onlinelicensing -sd ${HOME} -batch "setenv(\"CSCS_USER\",\"${USER}\"); setenv(\"CSCS_HOME\",\"${HOME}\"); run('~/my-job/runme.m');"
```
or, for interactive shells,
```bash
matlab -licmode onlinelicensing -sd ${HOME} -r "setenv(\"CSCS_USER\",\"${USER}\"); setenv(\"CSCS_HOME\",\"${HOME}\");"
```
as these variables will instead be expanded at job submission time, and replace occurrences of `${USER}` and `${HOME}` with `${CSCS_USER}` and `${CSCS_HOME}` in your scripts. Directly redefining `${USER}` and `${HOME}` *after* MATLAB startup may work as well, though it's not supported and may lead to issues.

Apart for these differences, all the [previous](#4-running-your-matlab-jobs) considerations apply here.