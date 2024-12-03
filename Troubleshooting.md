## **Troubleshooting**

*Author: Joshua Dowell*

### **Common Issues**

1. **Error: Missing Dependencies**
   - **Problem**: The program fails to start or throws an error related to missing modules.
   - **Solution**:
     Ensure you’ve installed all required dependencies by running:
     ```bash
     pip install -r requirements.txt
     ```

2. **Error: File Not Found**
   - **Problem**: The program cannot locate your audio files.
   - **Solution**:
     - Verify that your `.flac` files are placed in the `/dev-clean` folder.
     - Ensure the filenames do not contain unsupported characters.

3. **Error: Program Crashes**
   - **Problem**: The program stops unexpectedly or shows an unhandled exception.
   - **Solution**:
     - Check the logs for details on the error.
     - Verify that your audio files are valid and not corrupted.
     - Ensure your Python version is 3.8 or later.

4. **Visualizations Not Generated**
   - **Problem**: The `/visualizations` folder is empty after processing.
   - **Solution**:
     - Ensure you have `matplotlib` and `librosa` installed:
       ```bash
       pip install matplotlib librosa
       ```
     - Check that the `save_waveform` and `save_spectrogram` methods are correctly invoked.

5. **Processed Audio Missing**
   - **Problem**: The `/processed_audio` folder is empty after running the script.
   - **Solution**:
     - Verify the `/processed_audio` folder exists.
     - Check the permissions of the folder to ensure the script can write files.

6. **Unrecognized Audio Format**
   - **Problem**: The script cannot process certain audio files.
   - **Solution**:
     - Ensure your audio files are in `.flac` format.
     - Convert unsupported formats using a tool like Audacity or ffmpeg:
       ```bash
       ffmpeg -i input.mp3 output.flac
       ```

---

For additional assistance, check the project's GitHub Issues tab or contact your development team.