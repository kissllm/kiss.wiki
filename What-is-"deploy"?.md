This is a concept
```
Package manager   Host machine         Target machine (a folder or a chroot folder)
kiss itself       /usr/bin/kiss*       $KISS_ROOT/usr/bin/pkgs
```
Deploy: for developers, we don't copy kiss to Host on each modification, we link to there.
The deploy script is just an implementation. Actually I use another [layout_init](https://github.com/kissllm/dotconfig/blob/834c28863efe76c68800c57677e804de66a7f710/init/etc/profile.d/share#L460) script to do many related things together
```
	for item in $(\ls -1 "$MNG_ROOT/usr/bin" | grep kiss); do
		// link_correct "$MNG_ROOT/usr/bin/$item" "/usr/bin/"
	done
	for item in $(\ls -1 "$MNG_ROOT/usr/include" | grep kiss); do
		// link_correct "$MNG_ROOT/usr/include/$item" "/usr/include/"
	done
```