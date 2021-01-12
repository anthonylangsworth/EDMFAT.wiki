Elite: Dangerous Minor Faction Activity Tracker

# Release Process

1. Update the "this.version" value in load.py.
2. Stop EDMC.
3. Run deploy.cmd in the root folder to copy a clean version over.
4. Test the release as needed.
5. Delete the EDMFAT folder, normally `%USERPROFILE%\AppData\Local\EDMarketConnector\plugins\EDMFAT`, to clear out any cached files.
6. Run deploy.cmd in the root folder to copy a clean version over.
7. Create a ZIP file containing the EDMFAT folder.
8. Create a new release in github.
9. Upload the ZIP file created above.
10. Add a tag (usually in the form of x<major>.<minor>).
11. Add a name and comment.
12. Publish the release.