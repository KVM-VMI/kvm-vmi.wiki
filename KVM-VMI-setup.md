This Wiki page will help you setup KVM-VMI.

To remove any ambiguity with the naming, you are going setup the `KVMi` (KVM introspection subsystem) version of KVM-VMI.

KVM-VMI started with VMI patches from a project called [`Nitro`](https://www.sec.in.tum.de/assets/staff/pfoh/PfohSchneider2011a.pdf).

`Nitro` is not maintained anymore, and a new patch (with a completely different API) has been developed by BitDefender and proposed on the official KVM mailing list.
The review and integration of the patches is ongoing at this point.

Note: A submodule named `nitro` is still versioned in [KVM-VMI](https://github.com/KVM-VMI/kvm-vmi/tree/kvmi), but it is not used.

This setup will help you configure 3 components:
- `KVM`
- `QEMU`
- `LibVMI`

# KVM