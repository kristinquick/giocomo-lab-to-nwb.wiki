# Project Outline

<img src="https://user-images.githubusercontent.com/5963793/61595385-90099e80-abc4-11e9-8b09-8193b1f4e286.png" width="600">

Diagram of the planned additions to the data analysis pipeline for NWB:N 2.0 integration. Blue: C++, orange: MATLAB, purple: python.

## Part One
NWB:N integration will be accomplished by building a custom python program to convert from the output of the synchronization step to NWB:N 2.0. This will allow the lab to archive and share processed data in NWB:N 2.0 will facilitate development of tools that work directly with NWB:N 2.0 files, and will allow the lab to access the growing set of tools emerging in the community that work directly with NWB:N 2.0 files. We will demonstrate the usage of these tools for neuropixel data.
-[] create python project (giocomo-lab-to-nwb)
-[] load .mat file into python
-[] create NWB file
--[] create GUI for user to input general experiment metadata before running file conversion
--[] add virtual and physical position data
--[] add lick information
-[] 