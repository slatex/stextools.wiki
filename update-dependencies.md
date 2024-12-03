# `update-dependencies`

This command updates the archive dependencies (in `META-INF/MANIFEST.MF`).
Example usages:
```bash
# always ask before updating (other modes: test, write)
stextools update-dependencies --mode=ask
# only consider smglom archives
stextools update-dependencies --mode=ask --filter='smglom/*'
```
