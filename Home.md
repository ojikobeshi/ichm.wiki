This is a forked repository. I am copying a specific comment/reply to an issue from the iCHM repository for posterity here:

> zj299792458 commented on Apr 28, 2016 • edited
> @garymaxallen
> @garymaxallen
> Code is dead but people is alive. Check TARGET details, in the General tab you can see 3 missing frameworks in Embedded Binaries section. So just do a little search you can @build the first chm_lib.framework from this project: https://github.com/lvivski/chm_lib.git . Just clone it, run build.sh, and add the damn chm_lib.framework from release folder to our Embedded Binaries. The other 2 frameworks you can steal them from this project: https://github.com/jjgod/nally (Don't let author know). They are all well-compiled, just copy and paste and add them to Embedded Binaries (remove all previous frameworks that looks red to you). And boom! You are good to go.
