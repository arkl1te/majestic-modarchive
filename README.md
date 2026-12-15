# ModArchive Music

A plugin for [Majestic Media Player](https://github.com/arkl1te/majestic-media-player):
random modules from [The Mod Archive](https://modarchive.org), played one after
another (Run > ModArchive Music), kept or not, with their tags and ReplayGain.

Majestic's releases bundle it. To build it yourself:

```
./build.sh          # modarchive.so (Linux) or modarchive.dll (Windows, Git Bash)
./build.sh dist     # and the release zip in dist/
```

It needs git and Nim 2.2; on Windows Visual Studio. `deps.lock` pins what it
fetches: zippy, and the plugin interface's Nim side from Majestic's repository.
Cloned into a Majestic checkout as `plugins/modarchive`, it builds against that
checkout's interface instead, and `make run` there loads it.

ISC license (LICENSE); zippy: see `licenses/README.txt`.
