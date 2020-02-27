# Notes on the source

Gloom makes heavy use of 16.16 fixed-point maths (old Amiga Blitz Basic users will recognise this as the "Quick" data type). But going through the code caused my to scratch my head on occasion - sometimes some fields seemed to being used as an integer, and sometimes as a Quick. For instance, there's a "frame" field that holds the animation frame of objects.

```
ob_frame	rs.l	1	;anim frame
ob_framespeed	rs.l	1	;anim frame
```

Framespeed is added onto frame to animate things as you'd expect:

```
move.l	ob_framespeed(a5),d0
add.l	d0,ob_frame(a5)
```

And is clearly a Quick if you look at how it's been set up for the objects:

```
.ob_framespeed	dc.l	$7000
.ob_framespeed	dc.l	$08000
.ob_framespeed	dc.l	$08000
.ob_framespeed	dc.l	$08000
.ob_framespeed	dc.l	$08000
.ob_framespeed	dc.l	$08000
...
```

But sometimes `frame` would be set up directly, and looked like an integer:

```
	move	#1,ob_frame(a5)
	move.l	#$2000,ob_framespeed(a5)
```

The answer is the difference between `move` and `move.l`. 68K has 32bit .l, 16bit .w, and 8bit .b operations. The assembler used assumes anything without an explicit type is .w. By doing 16bit .w operation on Quick types in memory, _the integer part of a Quick can be directly manipulated_. 

The integer part is used because 68K is big-endian. Note a .w move from a register, rather than memory, would get the fractional part.
