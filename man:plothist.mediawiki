Use the <tt>plothist</tt> tool to plot the results of [[man:w_pdist|<tt>w_pdist</tt>]].  This tool uses an ''hdf5'' file as its input (i.e. the output of another analysis tool), and outputs a ''pdf'' image.

The <tt>plothist</tt> tool operates in one of three (mutually exclusive) plotting modes:  

* '''<tt>evolution</tt>''': Plots the relevant data as a time evolution over specified number of simulation iterations
* '''<tt>average</tt>''': Plots the relevant data as a time average over a specified number of iterations
* '''<tt>instant</tt>''': Plots the relevant data for a single specified iteration


== Overview ==

The basic usage, independent of plotting mode, is as follows:

usage:
 $WEST_ROOT/bin/plothist [-h] [-r RCFILE] [--quiet | --verbose | --debug] [--version]
                         {instant,average,evolution} input ...

Note that the user must specify a plotting mode (i.e. '<tt>instant</tt>', '<tt>average</tt>', or '<tt>evolution</tt>') and an input file, <tt>input</tt>.

Therefore, this tool is always called as:

 $WEST_ROOT/bin/plothist mode input_file [''other options'']


=== '<tt>instant</tt>' mode ===

usage:
 $WEST_ROOT/bin/plothist instant [-h] input [-o PLOT_OUTPUT]
                                 [--hdf5-output HDF5_OUTPUT] [--text-output TEXT_OUTPUT]
                                 [--title TITLE] [--range RANGE] [--linear | --energy | --log10]
                                 [--iter N_ITER] 
                                 [DIMENSION] [ADDTLDIM]

=== '<tt>average</tt>' mode ===

usage:
 $WEST_ROOT/bin/plothist average [-h] input [-o PLOT_OUTPUT]
                                 [--hdf5-output HDF5_OUTPUT] [--text-output TEXT_OUTPUT]
                                 [--title TITLE] [--range RANGE] [--linear | --energy | --log10]
                                 [--first-iter N_ITER] [--last-iter N_ITER]                           
                                 [DIMENSION] [ADDTLDIM]

=== '<tt>evolution</tt>' mode ===

usage:
 $WEST_ROOT/bin/plothist evolution [-h] input [-o PLOT_OUTPUT]
                                   [--hdf5-output HDF5_OUTPUT]
                                   [--title TITLE] [--range RANGE] [--linear | --energy | --log10]
                                   [--first-iter N_ITER] [--last-iter N_ITER]
                                   [--step-iter STEP]                                   
                                   [DIMENSION]
 
== Command-Line Options ==

See the [[UserGuide:ToolRefs|general command-line tool reference]] for more information on the general options.

Unless specified (as a '''Note''' in the command-line option description), the command-line options below are shared for all three plotting modes

=== Input/output options ===

No matter the mode, an input ''hdf5'' file must be specified.  There are three possible outputs that are mode or user-specified: A text file, an ''hdf5'' file, and a pdf image.

==== Specifying input file ====

;'''''<code>input</code>'''''
: Specify the input ''hdf5'' file ''<tt>input</tt>. This is the output file from a previous analysis tool (e.g. 'pcpdist.h5')

==== Output plot pdf file ====

;'''<code>-o ''plot_output'', --plot_output ''plot_output''</code>'''
: Specify the name of the pdf plot image output ('''Default:''' 'hist.pdf').  
: '''Note:''' You can suppress plotting entirely by specifying an empty string as ''plot_output'' (i.e. <code>-o <nowiki>''</nowiki></code> or <code>--plot_output <nowiki>''</nowiki></code>)

==== Additional output options ====

Note: <tt>plothist</tt> provides additional, optional arguments to output the data points used to construct the plot:

;'''<code>--hdf5-output ''hdf5_output''</code>'''
: Output plot data ''hdf5'' file <tt>'hdf5_output'</tt> ('''Default:''' No ''hdf5'' output file)

;'''<code>--text-output ''text_output''</code>'''
: Output plot data as a text file named <tt>'text_output'</tt> ('''Default:''' No text output file)
: '''Note:''' This option is only available for 1 dimensional histogram plots (that is, <tt>'average'</tt> and <tt>'instant'</tt> modes only)

=== Plotting options ===

The following options allow the user to specify a plot title, the type of plot (i.e. energy or probability distribution), whether to apply a log transformation to the data, and the range of data values to include.

;'''<code>--title ''title'' </code>'''
: Optionally specify a title, ''<tt>title</tt>'', for the plot ('''Default:''' No title)

;'''<code>--range ''<nowiki>'</nowiki>LB, UB<nowiki>'</nowiki>''</code>'''
: Optionally specify the data range to be plotted as "<tt>LB, UB</tt>"  (e.g. <tt>' --range "-1, 10" '</tt> - note that the quotation marks are necessary if specifying a negative bound).  For 1 dimensional histograms, the range affects the y axis.  For 2 dimensional plots (e.g. evolution plot with 1 dimensional progress coordinate), it corresponds to the range of the color bar

==== Mutually exclusive plotting options ====

The following three options determine how the plotted data is represented ('''Default:''' <tt>'--energy'</tt>)

;'''<code>--energy </code>'''
: Plots the probability distribution on an inverted natural log scale (i.e. -ln[P(x)] ), corresponding to the free energy ('''Default''')

;'''<code>--linear </code>'''
: Plots the probability distribution function as a linear scale

;'''<code>--log10 </code>'''
: Plots the (base-10) logarithm of the probability distribution 

=== Iteration selection options ===

Depending on plotting mode, you can select either a range or a single iteration to plot.

'''<tt>'instant'</tt>''' mode only:

;'''<code>--iter ''n_iter'' </code>'''
: Plot the distribution for iteration <tt>''n_iter''</tt> ('''Default:''' Last completed iteration)

'''<tt>'average'</tt>''' and '''<tt>'evolution'</tt>''' modes only:

;'''<code>--first-iter ''first_iter'' </code>'''
: Begin averaging or plotting at iteration ''<tt>first_iter</tt>'' ('''Default:''' 1)

;'''<code>--last-iter ''last_iter'' </code>'''
: Average or plot up to and including ''<tt>last_iter</tt>'' ('''Default:''' Last completed iteration)

'''<tt>'evolution'</tt>''' mode only:

;'''<code>--iter_step ''n_step'' </code>'''
: Average every ''<tt>n_step</tt>'' iterations together when plotting in <tt>'evolution'</tt> mode ('''Default:''' 1 - i.e. plot each iteration)

=== Specifying progress coordinate dimension ===

For progress coordinates with dimensions greater than 1, you can specify the dimension of the progress coordinate to use, the of progress coordinate values to include, and the progress coordinate axis label with a single positional argument:

;'''<code>dimension </code>'''
: Specify <tt>'dimension'</tt> as '<tt>int[:[LB,UB]:label]</tt>', where '<tt>int</tt>' specifies the dimension (starting at 0), and, optionally, '<tt>LB,UB</tt>' specifies the lower and upper range bounds, and/or '<tt>label</tt>' specifies the axis label ('''Default:''' <tt>int</tt> = 0, full range, default label is 'dimension <tt>int</tt>'; e.g 'dimension 0')

For <tt>'average'</tt> and <tt>'instant'</tt> modes, you can plot two dimensions at once using a color map if this positional argument is specified:

;'''<code>addtl_dimension </code>'''
: Specify the other dimension to include as <tt>'addtl_dimension'</tt>

== Examples ==

These examples assume the input file is created using w_pcpdist and is named 'pcpdist.h5'

=== Basic plotting ===

Plot the energy ( -ln(P(x)) ) for the last iteration

 $WEST_ROOT/bin/plothist instant pcpdist.h5

Plot the evolution of the log10 of the probability distribution over all iterations

 $WEST_ROOT/bin/plothist evolution pcpdist.h5 --log10 

Plot the average linear probability distribution over all iterations

 $WEST_ROOT/bin/plothist average pcpdist.h5 --linear

=== Specifying progress coordinate ===

Plot the average probability distribution as the energy, label the x-axis 'pcoord', over the entire range of the progress coordinate

 $WEST_ROOT/bin/plothist average pcpdist.h5 0::pcoord

Same as above, but only plot the energies for with progress coordinate between 0 and 10

 $WEST_ROOT/bin/plothist average pcpdist.h5 '0:0,10:pcoord'

(Note: the quotes are needed if specifying a range that includes a negative bound)

(For a simulation that uses at least 2 progress coordinates) plot the probability distribution for the 5th iteration, representing the first two progress coordinates as a heatmap

 $WEST_ROOT/bin/plothist instant pcpdist.h5 0 1 --iter 5 --linear
