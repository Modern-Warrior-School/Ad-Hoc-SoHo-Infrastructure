# Known Issues
*Last Updated: 29 Dec 2026*

**The following are known issues that have been encountered with this repo. Please start here if trying to contribute to the repository andare unsure of where to begin. Additionally, please log any issues you find that are not currently listed here to make it easier for all of us to find and correct these issues.**

=======================================================================================================

Documentation still primarily reflects the orginial Raspberry Pi 5 Cluster architecture rather than the hardware agnostic structure that we are shifting towards. Additionally, much of the documentation hasn't be updated in years, nor does it accurately/adequately reflect what end users (or even contributing developers) need to know about the project. Documentation has always been my achillies heel as I tend to simply dive into the codebase without second thought, so any help in improving the documentation is always appreciated. **Also please try to remember to update the "Last Updated" line at the top of each document to reflect when changes were last made**

=======================================================================================================

When testing the security monitoring script locally on a fresh Debian Trixie installation on a Dell Latitude 5400 with 32GB RAM, the following terminal errors result, likely due to the test flag not being properly defined or a syntax error. This script however is only an early proof of concept anyway, but should be addressed before version 1.0.0 is released.

python3 scripts/security_monitor_v1.1.py --test
Unknown flag: --test. Defaulting to passive mode.
Running in passive mode. Monitoring system without active enforcement...
^CTraceback (most recent call last):
  File "/home/dev/Projects/Portable-Pi-5-Cluster-Server/scripts/security_monitor_v1.1.py", line 95, in <module>
    main();
    ~~~~^^
  File "/home/dev/Projects/Portable-Pi-5-Cluster-Server/scripts/security_monitor_v1.1.py", line 92, in main
    passive_mode()
    ~~~~~~~~~~~~^^
  File "/home/dev/Projects/Portable-Pi-5-Cluster-Server/scripts/security_monitor_v1.1.py", line 60, in passive_mode
    time.sleep(60)  # Adjust the frequency as needed
    ~~~~~~~~~~^^^^

=======================================================================================================

The web browser-based Flask dashboard is set up as a demo-first implementation without proper API endpoints or integrations with the expected hardware/software. This gives us a useful visualization and proof of concept, but is far from the expectedend result.

=======================================================================================================

Emergency Wipe and Reboot All functions should be seperated by a minimum of 10vh with a red dashed border with the heading "Danger Zone" in the sidebar with an authenticated confirmation modal to prevent accidential, irreversible actions while using familiar GitHub-style language that we have all come to appreciate.

=======================================================================================================
