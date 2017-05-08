search SAS upenn.edu, good cheatsheet for prob/stat



up vote
53
down vote
accepted
It is my solution for the same problem

Install TDM GCC x64.
Install Anaconda x64.
Open the Anaconda prompt
Run conda update conda
Run conda update --all
Run conda install mingw libpython
Install the latest version of Theano, pip install git+git://github.com/Theano/Theano.git
Run pip install git+git://github.com/fchollet/keras.git




h = hist(x)
h$density = h$counts/sum(h$counts)*100
plot(h,freq=FALSE)