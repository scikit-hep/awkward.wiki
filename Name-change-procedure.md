The Awkward/Uproot name migration has started: a _copy_ of the old packages, `uproot` and `awkward`, have been moved to qualified names, `uproot3` and `awkward0`. The movement of new packages to the old names will wait until the beginning of next week.

### What has happened so far:

   * New PyPI packages, `pip install uproot3 awkward0`, bring in Python packages with the same names: `import uproot3, awkward0`. Names are qualified throughout and the tests pass (i.e. no internal name mixups). Importing either of these raises a warning notifying users that the new packages are available.
   * `uproot3`, `awkward0`, and `uproot_methods` all have new minor versions (`uproot3==3.14.0`, `awkward0==0.15.0`, `uproot_methods==0.9.1` because of a naming bug-fix).
   * The PyPI packages named `awkward` and `uproot` are untouched, for now.
   * GitHub https://github.com/scikit-hep/awkward-array → https://github.com/scikit-hep/awkward-0.x
   * GitHub https://github.com/scikit-hep/uproot → https://github.com/scikit-hep/uproot3
   * Both GitHub repos have redirects from old URLs to new URLs.
   * Travis and AppVeyor automation has been removed (rather than updating the YAML). I'm hoping the updates to these libraries are infrequent enough that they can be handled manually. They have been for most of this year.
   * I don't see any reason to put `uproot3` and `awkward0` on conda-forge.

### What will happen next week (Nov 30 or Dec 1):

   * We'll try to close up ongoing PRs to `uproot4` and `awkward1`, then change names internally to `uproot` and `awkward`. Many lines will change.
   * The setup.py of these two libraries will be changed to point to the PyPI `uproot` and `awkward` packages and they'll be populated with versions `uproot==4.0.0rc1` and `awkward=1.0.0rc1`.
   * The readthedocs documentation for Uproot will be renamed from uproot4.readthedocs to uproot.readthedocs (overwriting the old). Awkward Array documentation is already pointing in the right place (because old Awkward documentation was incomplete).
   * The GitHub repos, https://github.com/scikit-hep/uproot4 and https://github.com/scikit-hep/awkward-1.0 _will not change_ until early next year. In the interim, I'll try to get Google to reindex: a few-month buffer is safe for URLs.
   * When `uproot==4.0.0` and `awkward=1.0.0` are no longer release candidates, dummy packages named `uproot4` and `awkward1` will be put in the old PyPI repos that do nothing but pull in the latest `uproot` and `awkward`. That way, scripts with qualified names continue to work (though maybe they should emit warnings).
No actions are required by the changes that have just happened (unless you want to test `uproot3` and `awkward0`, though I've already tested them on a fresh AWS instance). Next week's changes will require an action if you want to keep getting old versions:
```
import uproot3 as uproot
import awkward0 as awkward
```
