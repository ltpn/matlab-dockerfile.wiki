This repo contains a modified version of MATLAB's standard container that includes typical dependencies used in MATLAB jobs at LTPN.

The main purpose of having this container built via CI is to simplify running MATLAB workflows at CSCS, as they don't natively provide a MATLAB installation. Therefore, the easiest way to get started is via containers.

**Note:** only the two most recent versions of MATLAB are supported here. Older versions' containers may still be available, but will receive no updates.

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
mkdir -p "$HOME/.edf" && cat > "$HOME/.edf/matlab-r2025b.toml" <<'EOF'
image = "ghcr.io/ltpn/matlab:r2025b"
mounts = ["${SCRATCH}:${SCRATCH}", "${STORE}:${STORE}", "${HOME}:${HOME}"]
workdir = "${HOME}"
EOF
```
The environment above will let you run in an Ubuntu-based container with a MATLAB installation, with CSCS' `$HOME`, `$STORE`, and `$SCRATCH` available in the container at the usual locations.

Again, you only need to **do this once** or whenever you want to update the environment or create a new one (for example, if you want to use multiple versions of MATLAB).

## 3. Login into MATLAB
Run
```bash
srun --partition=debug -n1 --interactive --environment=matlab-r2025b --pty matlab -licmode onlinelicensing -batch "exit"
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
srun --environment=matlab-r2025b matlab -licmode onlinelicensing -batch "run('~/my-job/runme.m');"
```
You should adjust the options above accordingly, to specify e.g. constraints, wall time, resources, accounts, etc.

If you want to run `runme.m` from `~/my-job/`, you can add the following `srun` option:
```bash
--container-workdir=~/my-job/
```

You can use these commands in `#SBATCH` job scripts as well, although CSCS discourages the practice due to [several unexpected behaviors](https://docs.cscs.ch/software/container-engine/known-issue/#why-environment-as-sbatch-is-discouraged).