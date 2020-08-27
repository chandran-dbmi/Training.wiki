A comprehensive tutorial can be found [here.](https://www.tutorialspoint.com/unix/index.htm)

The following are some frequently used commands that are important to running our pipelines.

### Navigation and Paths
*	ls
	-l
	-h
*	pwd
*	cd
*	.
*	..
*	$HOME
*	ssh

### Files
*	mkdir
*	vim
*	https://vim.rtorr.com/
	-Focus on i, x, q!
*	cat
*	head
	-n
*	tail
	-n + -
*	cut
*	f
*	wc
	-l
	-c
*	less
*	| (pipe)
*	> (I/O redirection)
*	>> (I/O redirection)
*	grep
*	* (wildcard)
*	cp
	-r
*	mv
*	gunzip
*	chmod

### Jobs on HTC
*	module avail
*	module load
*	module purge
*	SLURM
     - https://crc.pitt.edu/sites/default/files/crc_quicksummary.pdf

### Misc
*	^c
*	history


## Unix Exercises
In the files section of this GitHub repository is a folder containing files for you to practice on.  Download it and try the following exercises:

1.	Navigate to the Fastq directory you downloaded and print its working directory
2.	Make a directory called “ILikeDBMI,” move into that directory, and using vim, make a file “hello.txt” that contains the text, “Hello world.” 
3.	Find the size of the fastq files while they’re compressed, uncompress them, and then find the size of the uncompressed version
4.	After uncompressing, how many lines are in each fastq file?
5.	Take the first four lines of “R1.fastq, and put them in a new file “foo1.fastq.” Take the last four lines of “R2.fastq” and put them in a new file “foo2.fastq.”
6.	Using one of the above commands, find the sequence "GCAT" in the R1.fastq and R2.fastq.
		Bonus: Put just the reads (not the file names) into a new file “GCAT.fastq”
7.	Move the “foo1.fastq” and foo2.fastq” to your home directory (Login node if on HTC).  Try to do it with one command, rather than moving them individually.
8.	Now change the permission of both the files in your home directory so that only people within our lab can read, write, and execute the files.
9.	(If on HTC) Check to see if the cellranger module is available, and if so, load the cellranger module into your environment.  Once loaded, purge the module from your environment.

