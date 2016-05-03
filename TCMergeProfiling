= Introduction =

Tilecache has the capability to merge multiple layers together
(http://openlayers.org/pipermail/tilecache/2008-June/001130.html).
This process uses !ImageMagick to merge images at request time. It can be expensive
where there are many images. The purpose of this document is to analyze the
performance and provide a faster solution.

The source code and data for the benchmarks are available at http://github.com/fredj/tc-bench/

The timing results have been reported in the spreadsheet at: http://github.com/fredj/tc-bench/tree/master, in the results/tc_bench.ods file.

= Approach =

Top down analysis: First start with timing from HTTP and then peel off the
layers to isolate the time critical code path.

= HTTP Analysis =

This is done using the Apache Bench tool, asking tiles with varying number of layers.
During the requests, the server load is analysed with the dstat tool:
{{{
dstat -v # shows IO, mem, CPU, and other counters.
}}}

Apache Bench is run directly from the server to lower network dependent noise.

[http://ec2-79-125-54-19.eu-west-1.compute.amazonaws.com/tilecache?FORMAT=image/png&LAYERS=Orte&SERVICE=WMS&VERSION=1.1.1&REQUEST=GetMap&STYLES=&SRS=EPSG:21781&BBOX=573600,183600,599200,209200&WIDTH=256&HEIGHT=256 link]
{{{
ab:
    1 layer
    10000 reqs, 1 concurrency



Concurrency Level:      1
Time taken for tests:   1.210 seconds
Complete requests:      1000
Failed requests:        0
Write errors:           0
Total transferred:      5200000 bytes
HTML transferred:       4882000 bytes
Requests per second:    826.23 [#/sec] (mean)
Time per request:       1.210 [ms] (mean)
Time per request:       1.210 [ms] (mean, across all concurrent requests)
Transfer rate:          4195.71 [Kbytes/sec] received

}}}

[http://ec2-79-125-54-19.eu-west-1.compute.amazonaws.com/tilecache?FORMAT=image/png&LAYERS=Orte,PointsHotel&SERVICE=WMS&VERSION=1.1.1&REQUEST=GetMap&STYLES=&SRS=EPSG:21781&BBOX=573600,183600,599200,209200&WIDTH=256&HEIGHT=256 link]
{{{
2 layers



Concurrency Level:      1
Time taken for tests:   24.152 seconds
Complete requests:      1000
Failed requests:        0
Write errors:           0
Total transferred:      5497000 bytes
HTML transferred:       5179000 bytes
Requests per second:    41.40 [#/sec] (mean)
Time per request:       24.152 [ms] (mean)
Time per request:       24.152 [ms] (mean, across all concurrent requests)
Transfer rate:          222.26 [Kbytes/sec] received

}}}

dstat result: The system load clearly indicates a CPU bound process.

[http://ec2-79-125-54-19.eu-west-1.compute.amazonaws.com/tilecache?FORMAT=image/png&LAYERS=Orte,PointsHotel,PointsBedBreak,PointsJugen,PointsBackpacker,PointsGruppen,PointsUbernachten,PointsBauernhof,PointsFerien,PointsCamping,Slowup,Kantone,Gemeinden,VelolandRoutenRegional,VelolandRoutenNational,VelolandEtappenRegional,VelolandEtappenNational,VelolandService,VelolandMiet,VelolandBahnBusSchiff,VelolandLokaleAngebote,Wanderwegnetz,WanderlandRoutenRegional,WanderlandEtappenRegional,WanderlandEtappenNational,WanderlandRoutenNational,WanderlandBahnBusSchiff,WanderlandLokaleAngebote,MtblandRoutenNational,MtblandRoutenRegional&SERVICE=WMS&VERSION=1.1.1&REQUEST=GetMap&STYLES=&SRS=EPSG:21781&BBOX=573600,183600,599200,209200&WIDTH=256&HEIGHT=256 link]
{{{
30 layers:



Concurrency Level:      1
Time taken for tests:   22.333 seconds
Complete requests:      100
Failed requests:        0
Write errors:           0
Total transferred:      5597300 bytes
HTML transferred:       5565500 bytes
Requests per second:    4.48 [#/sec] (mean)
Time per request:       223.334 [ms] (mean)
Time per request:       223.334 [ms] (mean, across all concurrent requests)
Transfer rate:          244.75 [Kbytes/sec] received

dstat: CPU bound
}}}

[http://ec2-79-125-54-19.eu-west-1.compute.amazonaws.com/tilecache?FORMAT=image/png&LAYERS=Orte,PointsHotel,PointsBedBreak,PointsJugen,PointsBackpacker,PointsGruppen,PointsUbernachten,PointsBauernhof,PointsFerien,PointsCamping,Slowup,Kantone,Gemeinden,VelolandRoutenRegional,VelolandRoutenNational,VelolandEtappenRegional,VelolandEtappenNational,VelolandService,VelolandMiet,VelolandBahnBusSchiff,VelolandLokaleAngebote,Wanderwegnetz,WanderlandRoutenRegional,WanderlandEtappenRegional,WanderlandEtappenNational,WanderlandRoutenNational,WanderlandBahnBusSchiff,WanderlandLokaleAngebote,MtblandRoutenNational,MtblandRoutenRegional,MtblandEtappenNational,MtblandEtappenRegional,MtblandLokaleAngebote,MtblandBahnBusSchiff,MtblandMiet,MtblandService,SkatinglandRoutenNational,SkatinglandRoutenRegional,SkatinglandEtappenNational,SkatinglandEtappenRegional,SkatinglandLokaleAngebote,SkatinglandBahnBusSchiff,KanulandRoutenRegional,KanulandEtappenRegional,KanulandEtappenNational,KanulandRoutenNational,KanulandRafting,KanulandBahnBusSchiff,KanulandClub,KanulandBbangebote,OffentlicherBahn,OffentlicherBus,OffentlicherTramBus,OffentlicherSchiff,OffentlicherSeilbahn,OffentlicherStandseilbahn,NaturLandschaft,IVS,Migros&SERVICE=WMS&VERSION=1.1.1&REQUEST=GetMap&STYLES=&SRS=EPSG:21781&BBOX=573600,183600,599200,209200&WIDTH=256&HEIGHT=256 link]
{{{
59 layers


Concurrency Level:      1
Time taken for tests:   30.061 seconds
Complete requests:      100
Failed requests:        0
Write errors:           0
Total transferred:      5294300 bytes
HTML transferred:       5262500 bytes
Requests per second:    3.33 [#/sec] (mean)
Time per request:       300.609 [ms] (mean)
Time per request:       300.609 [ms] (mean, across all concurrent requests)
Transfer rate:          171.99 [Kbytes/sec] received
}}}

To see of the merging of the layers is the time critical operation, let's try
commenting the PNG decoding and merging operations.

{{{
59 layers, PIL paste call commented:

Concurrency Level:      1
Time taken for tests:   3.084 seconds
Complete requests:      100
Failed requests:        0
Write errors:           0
Total transferred:      510100 bytes
HTML transferred:       478300 bytes
Requests per second:    32.43 [#/sec] (mean)
Time per request:       30.838 [ms] (mean)
Time per request:       30.838 [ms] (mean, across all concurrent requests)
Transfer rate:          161.54 [Kbytes/sec] received
}}}

Analysis: Same performance than merging two layers. Decode and merging is the significant operation.

Conclusion:
The PNG decoding, merging and compression are the significant operations.
They should be analyzed in more detail.

= !TileCache benchmarking without HTTP =

The next benchmark calls !TileCache directly, without going through HTTP. This
benchmark will allow us to run the process under the Python profiler in order
to get detailed results. The previous section showed that the HTTP layer is
not the performance issue.

The benchmark is the Python script tc-bench.py. You need to have !TileCache
package installed in the Python path.
It can run in two modes:
 * --fetcher=http: does HTTP requests for getting the images
 * --fetcher=tc: access images directly through !TileCache

When using --fetcher=http, use the --server option to specify the server.
For instance
{{{
--server=veloland0t.bgdi.admin.ch
--server=ec2-79-125-54-19.eu-west-1.compute.amazonaws.com
}}}

The --profile option runs the benchmark under the Python profiler.

After running with --profile, run the  profile_stats.py Python script to
generate the profile statistics.

Results:
{{{

$ python tc-bench.py -c10 -l1 -v
mean duration:  0.149607658386  ms
$ python tc-bench.py -c10 -l2 -v
mean duration:  18.2760238647  ms

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
       10    0.140    0.014    0.140    0.014 {built-in method encode}
       20    0.052    0.003    0.052    0.003 {built-in method decode}
       10    0.016    0.002    0.016    0.002 {built-in method paste}

$ python tc-bench.py -c10 -l30 -v
mean duration:  136.935114861  ms

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
      400    0.492    0.001    0.492    0.001 {built-in method decode}
      290    0.379    0.001    0.379    0.001 {built-in method paste}
       10    0.318    0.032    0.318    0.032 {built-in method encode}

$ python tc-bench.py -c10 -l59 -v
mean duration:  217.402815819  ms



   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
      690    1.073    0.002    1.073    0.002 {built-in method decode}
      580    0.838    0.001    0.838    0.001 {built-in method paste}
       10    0.329    0.033    0.329    0.033 {built-in method encode}

}}}

Analysis: The Python profiler results show that most of the time is spent in three
methods:

 * decode: PNG image decoding in PIL (native code)
 * paste: PNG image merging in PIL (native code)
 * encode: PNG image encoding in PIL (native code)

= Lowlevel Python benchmark =

The previous section showed that all the time is spent in PIL. In order to get
more detailed results for each critical operations, we use a low level Python
benchmark that does only the Image operations, outside of the !TileCache
environment.

The benchmark is in the lowlevel-bench.py Python script.

The benchmarks repeats merging operations of 59 layers and measures the time
spent in each opeartion (decoding, merging, encoding).
Results:
{{{

tag decode
        arith mean duration:  2.02643087355  gmean 1.89578098261  ms stddev: 0.899062375455
tag merge
        arith mean duration:  1.40673292094  gmean 0.0  ms stddev: 0.405249438337
tag encode
        arith mean duration:  32.7089548111  gmean 32.5908742146  ms stddev: 2.90871934311
tag global
        arith mean duration:  235.356888771  gmean 235.006493376  ms stddev: 12.9491253985

}}}

= Cairo Benchmark =

Cairo is a graphic Library implemented in C which has good performance due to its
usage in high profile applications such as Gtk, Firefox. It will also be used in
future versions of Mapserver.

The benchmark implements the same operations as the Lowlevel Python benchmark,
implemented using Cairo.

Instructions for compiling:

First, generate the headers containing images and configuration:
python lowlevel-bench.py --generate-headers

You need to have the "cairo gdk-pixbuf-2.0 gdk-2.0" development packages installed.
You also need make and a c++ compiler.

Then you need to edit bench-cairo.cpp and configure paths and options.

Type "make" to compile the benchmark.

To run the benchmark, launch the "bench-cairo" command.

Results
{{{
Time for tag decode
  mean 2.02669
Time for tag merge
  mean 0.0983925
Time for tag encode
  mean 16.6142
Time for tag global
  mean 142.422
}}}

These results use the Cairo built-in PNG loader and writer. The PNG writer has
no way to configure the compression level. In order to see if using a lower
compression level might be useful, we modified the Cairo library with the following
patch:
{{{
cairo-png.c:
    png_set_write_fn (png, closure, write_func, png_simple_output_flush_fn);

+    png_set_compression_level (png, Z_NO_COMPRESSION);

    switch (image->format) {
    case CAIRO_FORMAT_ARGB32:
}}}

The following table shows the resulting PNG size and encoding time for each
compression level:
{{{

Z_NO_COMPRESSION
    9ms
    200k

Z_BEST_SPEED
    10ms
    44k

Z_DEFAULT_COMPRESSION
    15ms
    40k
}}}

Analysis: The Z_BEST_SPEED compression level is by far the option with the best
time/png size ratio.


== TIFF tests ==

Tiff format is not compressed. It may be a good candidate for a better image
decoding time.

The following command was used to convert the images:
{{{ for f in $(find -name "006.png"); do  convert $f ${f%%png}tiff ; done }}}

However, the library cound't read the resulting PNG.
{{{
Can't read the TIFF files:

Unable to read file: Failed to load image
'.../veloland/PointsBackpacker/17/000/000/006/000/000/006.tiff':
Failed to load RGB data from TIFF file: Sorry, can not
handle contiguous data with PhotometricInterpretation=1,
and Samples/pixel=2 and Bits/Sample=1

}}}

pngtotiff was used. Note that it doesn't preserve the alhpa channel
{{{
for f in $(find -name "006.png"); do pngtopnm $f | pnmtotiff > ${f%%png}tiff ; done
}}}

The timing results are visible in the spreadsheet (see above for URL).

== Varying PNG compression level in input ==

The purpose of this test is to analyze which PNG compression level offers the
best performance in the decoding phase.

The first step is to convert the images to the various formats:

{{{

uncompressed format:

for f in $(find -name "006.png"); do convert $f -quality 0  ${f%%.png}_uncompressed.png  ; done

compressed with imagemagick:

for f in $(find -name "006.png"); do convert  $f -quality 100 ${f%%.png}_compressed_im.png  ; done

compressed with optipng:

for f in $(find -name "006.png"); do optipng -nc  $f -out  ${f%%.png}_compressed.png  ; done

}}}

Results:
{{{

RESULTS:

PNG as output by Mapserver:

Time for tag decode
  mean 2.17879
Time for tag merge
  mean 0.108721
Time for tag encode
  mean 11.5476
Time for tag global
  mean 147.084

    GDK_PB: 2.26

    size: 287942

PNGCompressed with optipng:

Time for tag decode
  mean 2.04483
Time for tag merge
  mean 0.10769
Time for tag encode
  mean 11.8953
Time for tag global
  mean 139.467

    GDK_PB: 2.1

    -> 5% perf gain

    size: 118496

PNG uncompressed:

Time for tag decode
  mean 2.29173
Time for tag merge
  mean 0.110939
Time for tag encode
  mean 11.8637
Time for tag global
  mean 154.182

    GDK_PB: 2.6

    -> small perf loss

    size: 177322

PNG compressed with imagemagick:

Time for tag decode
  mean 1.9737
Time for tag merge
  mean 0.105909
Time for tag encode
  mean 11.3929
Time for tag global
  mean 134.638

    GDK_PB: 2.2

    -> small perf gain

    size: 128618
}}}

Analysis:
In conclusion, we have a gain of a few percent at
the use of compression optipng or !ImageMagick. It is
surprising because one might imagine that the non-compressed images
are faster to decode.
One possible explanation is that the decompression algorithm PNG
is very efficient and therefore decrease the time decoding by a small amout,
which is offset by a gain of time due to the fact
having smaller images (and thus a reading and
memory operations faster (better use of cache
memory, ...)).

So the good news:
It can compress images and we will always have the best time
decoding.

But the bad news:
We can not win on the time of decoding using PNG images
slightly compressed.

== Intel IPP library ==

Intel® Integrated Performance Primitives (Intel® IPP) is an extensive library of multicore-ready, highly optimized software functions for digital media and data-processing applications.

It contains libraries for reading/writing PNG files and merging them.

We used the uic_transcoder_con utility provided in the uic example packages to do the PNG encoding decoding timing.

TODO: insructions for patching the sample.

{{{
cd /path/to/ipp/ipp-samples/image-codecs/uic
 ./build32.sh

If you get the error message:
    Error message:
    hidden symbol `__stack_chk_fail_local'

Modify makefile:

-CFLAGS += -O2
+CFLAGS += -O2 -fno-stack-protector

}}}

Results:

{{{
Time for tag decode
  mean 2.46085
Time for tag encode
  mean 10.2053
Time for tag global
  mean 13.6786
}}}

Analysis: IPP is not faster than using Cairo+Gdk-Pixbuf with a fast PNG encoding option.

= Testing the influence of image size =

The tiles being tested are of 256x256 size. It could be interesting to see
if performance is influenced by other image size.

Command for creating other tile size, replace SIZE by the wanted size.
{{{
for f in $(find -name "006.png"); do convert $f -filter Point -resize SIZExSIZE ${f%%.png}_SIZE.png; \
          optipng -nc   ${f%%.png}_SIZE.png -out ${f%%.png}_SIZE_compressed.png ; done

}}}

In bench-cairo.cpp, use the settings:
{{{
#define SUFFIX "_SIZE_compressed"
#define IMAGE_WIDTH SIZE
#define IMAGE_HEIGHT SIZE
}}}

Results are available in the spreadsheet (see above for URL). The results are
in the !ImageSize tab. 

'''Analysis:'''

The interesting number in the spreadsheet is the time for processing one pixel
in each of the decode/merge/encode operations. With this metric, it is possible
to see what image size implies the best performances.

What we can see from the graph is that the total processing time per pixel tends
to be higher for small images. This should be explained by the overhead of
small file manipulation.

There is a local minimum for 256x256 image size. Larger images tends to have
a worse processing time per pixel. For very large image, this tendency is inverted
and they get better performance.

In conclusion, we can see that the best size for tiles is to have images of 256x256 pixels in size.
Although very large images show better performances, this is not practical in the
context of the Web Application.

= Timing results =

Available in the spreadsheet file (see above for link).

= Conclusion =

In conclusion, I suggest to develop a native Python module that uses the Cairo library and GdkPixbuf
to read (and/or write) the images.

= Profiling with JMeter =

The tests done with jmeter 2.3.4. The JMeter test files and results can be found in the jmeter directory in the tc-bench repository (see top of page for location).

The test Plan is a simulation of a session where the user navigates on the map, zooms and toggles a few layers. The JMeter test plan file saved in {{{jmeter/Test Plan.jmx}}} of the tc-bench repository. This tutorial explains how to setup JMeter for recording the session and replaying it: http://jakarta.apache.org/jmeter/usermanual/jmeter_proxy_step_by_step.pdf.

The tests was run with 10 users and a 10 seconds ramp-up time. Requests are issued one after another (JMeter doesn't record request times when using the proxy setting).
While the test is running, server performance measurements are recorded on the server using the dstat tool. (command line: {{{dstat -v -o dstat_$(date +%s)_LABEL.csv 10}}} ).

Results:
 * The results are in the {{{summary_TYPE_NNu_tryT.csv}}} files, where:
  * TYPE = im when using the image_merge module, pil otherwise
  * NN = number of users, tested with 10.
  * T = try number (tests were repeated several times to check result variability).
 * System measured metrics are in the {{{dstat_TIMESTAMP_TYPE_NNu_tryT.csv}}} files.

 * Average time for tilecache requests
  * before: 333
  * after: 241
  * improvement: 24%
 * Average time for all requests:
  * before: 322
  * after: 265
  * improvement: 17%

Server metrics: The load average maximum is higher after the change, but the tests run in less time. That result is expected, because processes can be run more quickly, which means the OS is able to keep more of them on the process queue.

'''Analysis''': 

The improvements on the tilecache requests match the result found using Apache Bench, which is good.
As expected, the average on all requests is a bit lower because significant time is spent fetching other resources such as static files or map queries.
