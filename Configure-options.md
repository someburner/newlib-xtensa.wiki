```
  --disable-option-checking  ignore unrecognized --enable/--with options
  --disable-FEATURE       do not include FEATURE (same as --enable-FEATURE=no)
  --enable-FEATURE[=ARG]  include FEATURE [ARG=yes]
  --enable-multilib         build many library versions (default)
  --enable-target-optspace  optimize for space
  --enable-malloc-debugging indicate malloc debugging requested
  --enable-newlib-multithread        enable support for multiple threads
  --enable-newlib-iconv     enable iconv library support
  --enable-newlib-elix-level         supply desired elix library level (1-4)
  --disable-newlib-io-float disable printf/scanf family float support
  --disable-newlib-supplied-syscalls disable newlib from supplying syscalls
  --disable-dependency-tracking  speeds up one-time build
  --enable-dependency-tracking   do not reject slow dependency extractors
  --enable-maintainer-mode  enable make rules and dependencies not useful
              (and sometimes confusing) to the casual installer
```

```
# removed
--enable-newlib-iconv
--enable-newlib-elix-level
# optimize for space
--enable-target-optspace
--enable-newlib-io-float
```

### old defaults

```
nano +719 newlib/libc/machine/xtensa/configure

enable_multilib
enable_target_optspace
enable_malloc_debugging
enable_newlib_multithread
enable_newlib_iconv
enable_newlib_elix_level
enable_newlib_io_float
enable_newlib_supplied_syscalls
enable_dependency_tracking
enable_maintainer_mode
```

### ctng edits for local build

```diff
 ### NEWLIB / LIBC ###
-CT_NEWLIB_V_2_2=y
+CT_NEWLIB_V_3_3=y
 # set to develop src, no patches
-CT_NEWLIB_SRC_DEVEL=y
-CT_NEWLIB_DEVEL_VCS_git=y
-CT_NEWLIB_DEVEL_VCS="git"
-CT_NEWLIB_DEVEL_URL="https://github.com/someburner/newlib-xtensa.git"
-CT_NEWLIB_DEVEL_BRANCH="xtensa-2_2_0-opensdk"
-CT_NEWLIB_DEVEL_REVISION=""
-CT_NEWLIB_DEVEL_SUBDIR=""
-CT_NEWLIB_DEVEL_BOOTSTRAP=""
+CT_NEWLIB_SRC_CUSTOM=y
+CT_NEWLIB_CUSTOM_LOCATION="/opt/toolchains/tmp/newlib-xtensa"
+#CT_NEWLIB_SRC_DEVEL=y
+#CT_NEWLIB_DEVEL_VCS_git=y
+#CT_NEWLIB_DEVEL_VCS="git"
+#CT_NEWLIB_DEVEL_URL="https://github.com/someburner/newlib-xtensa.git"
+#CT_NEWLIB_DEVEL_BRANCH="xtensa-2_2_0-opensdk"
+#CT_NEWLIB_DEVEL_REVISION=""
+#CT_NEWLIB_DEVEL_SUBDIR=""
+#CT_NEWLIB_DEVEL_BOOTSTRAP=""
```

### gotchas

```
# either comment this out
newlib/libc/include/sys/types.h
73:typedef	__uint32_t	in_addr_t;	/* base type for internet address */


# or change lwip2 makefile to use newlib provide def
makefiles/Makefile.defs
-DIN_ADDR_T_DEFINED
```