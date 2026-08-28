# makedumpfile

The makedumpfile can make a Linux crash dump smaller.

## Features

- Exclude unnecessary pages for crash analysis
- Compress dump data with zlib, lzo, snappy, or zstd
- Multi-thread processing

## Bugs / Patches

**CAUTION: Sorry, but currently we do not accept Pull Requests via GitHub, we accept patches posted to the kexec mailing list.**

If you find a bug, please search the archives of kexec mailing list for similar problems first.
- kexec Archives (http://lists.infradead.org/pipermail/kexec/)
- kexec.lists.infradead.org archive mirror (https://lore.kernel.org/kexec/)

If you report a bug, we would prefer you to report it to the kexec mailing list below rather than submit a GitHub issue or pull request, because the mailing list has a lot of contributors to makedumpfile.
- kexec mailing list &lt;kexec@lists.infradead.org&gt;

You can subscribe to the list here.
- kexec Info Page (http://lists.infradead.org/mailman/listinfo/kexec)

## Extensions
The extension feature of makedumpfile utilizes kernel kallsyms and BTF information
to flexibly perform tasks such as excluding or retaining pages and removing sensitive data.
The available extensions are listed below.

- amdgpu_filter
  - Author: Tao Liu (ltao@redhat.com)
  - Link: https://github.com/liutgnu/mkdf-extension-amdgpu-mm-filtering
  - Description: Filters out mm pages occupied by AMDGPU during kdump,
    since AMDGPU mm pages are useless for analyze kernel panic issues.

- elfheader
  - Author: Stephen Brennan (stephen.s.brennan@oracle.com)
  - Link: (Temporary) https://lore.kernel.org/kexec/20260820233116.3105747-10-stephen.s.brennan@oracle.com/
  - Description: Includes the first page of any ELF file in the page cache
    which is mapped to userspace. This inspired by bit 4 of
    coredump_filter (see core(5)) for userspace core dumps. By including
    the header of an ELF file, it's likely that a debugger can identify
    its build ID and use that to find debugging information for it. This
    helps when used in combination with the userstack extension.

- userstack
  - Author: Stephen Brennan (stephen.s.brennan@oracle.com)
  - Link: (Temporary) https://lore.kernel.org/kexec/20260820233116.3105747-9-stephen.s.brennan@oracle.com/
  - Description: Attempts to include the memory pages for each userspace
    thread's stack. This can make it possible to unwind userspace process
    stacks using a vmcore, for example with drgn's contrib/pstack.py script.
