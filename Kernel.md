# How to generate a kernel
For the Bm-Bcall-Detector

## Description

The kernel is a template of a B call that the detector will use to find other calls in a dataset. The kernel is comprised of four segments. You will collect frequency (Hz) values at fixed time intervals (0, 1.5, 3, 4.5, and 10 seconds) for 30 excellent-quality B calls, each at least 24 hours apart, and average these values across all calls to determine the kernel. 

![bcall](https://user-images.githubusercontent.com/54909460/178126880-395e51bd-94c9-4324-84f9-90331411727c.jpg)

In SOCAL, kernels are typically made for the following months every year:
- June
- October

The same kernel can be used for all sites within in a region.

💡 **Tip:** the calls chosen must be at least 24 hours apart to ensure that the call template you create truly represents an "average" call. If the calls that were averaged occur close together in time, there is a good chance they could be from the same whale. That would mean you've created a good call template that specific whale, but a bad template for the whole population. 

## Requirements
- MATLAB 2013b
- triton1.81.20161114-kernel folder
- kernel_gen.m
- loadkernelPicks.m

## Generate the kernel
1. Update kernel_gen.m with the appropriate deployment information

   ![kernelgen](https://user-images.githubusercontent.com/54909460/178126530-c5b007b3-2342-4d1d-b7bd-026c6215a229.png)

2. Run Triton (you may need to remove other versions of Triton from your path to ensure that 'triton1.81.20161114-kernel' is the version that opens)

3. Open the appropriate LTSA and create a log for B calls

4. Move to the start of the month for which you need to make a kernel

5. Begin to scan for B calls
   - Optimal window settings for the LTSA: 1 hour plot length, 0-300 Hz, Brightness 20 dB, Contrast 250%
   - Optimal window settings for the spectrogram: 60 s plot length, 0-200 Hz, FFT 2000, Overlap 90%, Brightness 20 dB, Contrast 250%
   - You are looking for strong calls (good SNR)

     ![callbox](https://user-images.githubusercontent.com/54909460/178126579-ebca40d7-3f15-4ae7-9417-4c978ea076c7.png)

6. When a call is selected, change the FFT length to 8,000

7. Using the cursor, draw a box around the call and press **B** to input start and end timestamps into the Log window

8. Double check the timestamps are accurate

9. In the Log window, select Tools > Generate kernel

   ![logbox](https://user-images.githubusercontent.com/54909460/178126596-718d065c-4d68-45d2-a784-a76c435dbc50.png)

10. Look at the Current Folder window in MATLAB to see the new .mat file created

11. Add a number to the .mat filename, otherwise your next call will overwrite these values

12. Check the values to make sure they make sense

    ![changenum](https://user-images.githubusercontent.com/54909460/178126619-06549b39-883b-4731-b0fa-bffda94935fb.png)

13. Log the call
    - Log **after** you check the values in case you decide to scrap the call

      ![logcall](https://user-images.githubusercontent.com/54909460/178126652-a97daafe-e0dd-469a-9b49-02da1e3b1cf5.png)

14. Skip 24 h ahead in the data and continue to scan for B calls, repeating steps 6-13 until you've measured at least 30 calls 

15. Once you’ve finished picking calls, open loadKernelPicks.m

16. Change the filename to reflect the names of the call .mat files

    ![loadkernpicks](https://user-images.githubusercontent.com/54909460/178126689-73770c51-c91a-4551-847c-f6e1b430abc5.png)

17. Run loadKernelPicks.m
    - If you get an error, that’s okay
    - Double check that the Calls variable is as big as you expect (number of calls x 5 points)
    - The kernel variable is the average of all the calls you measured
 
18. Note the kernel values somewhere (they will be used for running the B call detector)

## Next steps
If you've already [made a groundtruth](https://github.com/alrice12/Bm-Bcall-Detector/wiki/Groundtruth), you are now ready to [determine the threshold](https://github.com/alrice12/Bm-Bcall-Detector/wiki/Threshold)