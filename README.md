# Q4OS Desktop Profiler data

The predefined profiles of the Q4OS Desktop Profiler, the tool that turns a system into a full desktop, a basic or a pure one. Each `data/q4os_swprofiler/*.qdprrc` file lists the packages of one profile for one edition.

## Building

On Q4OS, in this folder:

```
sudo apt install build-essential
sudo apt build-dep ./
dpkg-buildpackage -b -uc -us
```

The package is created in the parent folder.

## License

GNU GPL version 3 with additional terms, see [NOTICE](NOTICE) and [LICENSE](LICENSE). Parts of other authors are listed in [debian/copyright](debian/copyright).
