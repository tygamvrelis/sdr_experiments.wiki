Welcome to the sdr_experiments wiki!

For getting set up on Windows, I recommend:
1. Install GNURadio from: https://wiki.gnuradio.org/index.php/InstallingGR (which eventually takes you to the download page here: http://www.gcndevelopment.com/gnuradio/index.htm)
2. Install (manually) the Gr-limesdr plugin for GNURadio from: https://wiki.myriadrf.org/Gr-limesdr_Plugin_for_GNURadio

Alternatively, you could try using the Pothos SDR environment mentioned on the page in step 2. I didn't have any luck using that method though (GNURadio wouldn't recognize LimeSDR blocks, and I couldn't find the examples they mentioned)

3. If needed, manually install the drivers for the LimeSDR according to the instructions here: https://wiki.myriadrf.org/LimeSDR_Windows_Driver_Installation. A good check for whether you need to do this is to see if you can open up LimeSuite, connect to the device, and read its temperature