Example page for test:

![stattLogo](https://github.com/stattlab/.github/assets/130336272/a81ad1bf-defa-4aac-b788-6e6774a17c01)

Example code:

`import numpy as np`

`import sys, re, os, gsd`

`import gsd.hoomd`
`import argparse`
`import numpy.ma as ma`
`import matplotlib.pyplot as plt`


`############################### PARSE ##################################`
`parser = argparse.ArgumentParser(description='Calculate velocity streamlines from gsd file')`

`non_opt = parser.add_argument_group('mandatory arguments')`

`non_opt.add_argument('-o','--out',\`
`                metavar='<hist-file-prefix>', dest='output_file',type=str,\`
`                required=True,help='Prefix for the output file')`

non_opt.add_argument('-i','--in',\
                metavar='<gsd-file>', dest='input_file',type=str,\
                required=True,help='input trajectory *.gsd file')

non_opt.add_argument('-b', '--binsize', dest='binsize',type=float,\
                default=0.5,\
                help='binsize for velocity histograms')

non_opt.add_argument('-s', '--skip', dest='skip',type=int,\
                default=0,\
                help='number of frames to skip at the beginning')

args = parser.parse_args()
output_file = args.output_file
input_file = args.input_file
binsize = args.binsize
skip = args.skip
`

Example link - old wiki:

http://statt.web.illinois.edu/wiki/doku.php?id=wiki:start