# 2019-08-07
Got a maintainer email from Martina Schmirl. I need to reduce the title to less than 65 characters and there were a number of requirements for running the examples. 

Fixing them now. 

# 2019-08-06

Adding examples to every function. BORING!!! But I think will be super-useful for other users.

Submitted to CRAN for the fourth time. I feel sorry for the amount of volunteer time I have already taken up. The "sin" I committed was writing to user's directory and not writing to `tempdir()`. I have fixed this. Along the way I have added the default `outdir` as writing to somewhere in `tempdir()` so the user doesn't have to specify `outdir = ` every time. 

I am also tempted to make `overwrite = getOption("disk.frame.overwrite.default")` and set the option to `TRUE` by default. As I find setting `overwrite=` annoying. But then again, people use `disk.frame` to manipulate large amounts of data so it's better to be safe and default to `overwrite = FALSE`.

I have submitted to CRAN but then realised that `setup_disk.frame(gui=T)` does NOT work if you started a fresh session of R