== This feature is currently being tested ==

The new module systems implements software modules into self-consistent groups which ensure that no conflicts exist between software packages or their dependencies.  This allows all software modules to be loaded at once. By loading a software environment via `module load env/env_name`, the software in the environment is added to the available software that you can `module load`.  To test the new software module environments on the ICL clusters, you need to `source` a setup script into your shell: `source /apps/spacks/2025-04-15/lmod.sh`. This will automatically load the default environment `env/gcc12-cuda12`.  You can then load software packages in the normal fashion:

```shell
[ICL:methane ~]$ module avail
----------------------- /apps/spacks/2025-04-15/share/spack/modules/gcc11-cuda12/linux-rocky9-x86_64 -----------------------
   amd-aocl/5.0                              kokkos/4.4.01                   py-distro/1.8.0
   amdblis/5.0                               krb5/1.21.3                     py-docutils/0.20.1
   amdfftw/5.0                               libbsd/0.12.2                   py-editables/0.5
   amdlibflame/5.0                           libdrm/2.4.123                  py-filelock/3.12.4
   amdlibm/5.0                               libedit/3.1-20240808            py-flit-core/3.9.0
   amdscalapack/5.0                          libevent/2.1.12          (L)    py-gast/0.5.4
   aocc/5.0.0                                libfabric/1.22.0                py-hatch-fancy-pypi-readme/23.1.0
   aocl-compression/5.0                      libffi/3.4.6                    py-hatch-vcs/0.4.0
   aocl-crypto/5.0                           libfuse/3.16.2                  py-hatchling/1.25.0
... truncated ...

[ICL:methane ~]$ module load openmpi
[ICL:methane ~]$ module list
Currently Loaded Modules:
  1) env/gcc11-cuda12     5) xz/5.4.6         9) libpciaccess/0.17  13) libevent/2.1.12  17) rdma-core/52.0
  2) glibc/2.34           6) zlib-ng/2.2.1   10) ncurses/6.5        14) numactl/2.0.18   18) ucx/1.15.0
  3) gcc-runtime/11.5.0   7) libxml2/2.13.4  11) hwloc/2.11.1       15) slurm/22.05.9    19) openmpi/5.0.5
  4) libiconv/1.17        8) cuda/12.6.2     12) openssl/3.4.0      16) libnl/3.3.0

[ICL:methane ~]$ which mpicc
/apps/spacks/2025-04-15/opt/spack/linux-rocky9-x86_64/gcc-11.5.0/openmpi-5.0.5-q7snv3f36umx32je5vjsirns62xbbyif/bin/mpicc
```

To view the other available software environments:

```shell
[ICL:methane ~]$ module avail env
----------------------- /apps/spacks/2025-04-15/share/spack/modules/gcc11-cuda12/linux-rocky9-x86_64 -----------------------
   py-virtualenv/20.26.5    python-venv/1.0

------------------------------------- /apps/spacks/2025-04-15/share/spack/modules/envs -------------------------------------
   env/gcc11-cuda11    env/gcc11-cuda12 (L)    env/gcc12-cuda12 (D)    env/gcc13-cuda12    env/gcc14-cuda12

```