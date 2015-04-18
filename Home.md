A very short how-to for the very basic version 1.0

    File file = new File("C:\\path\\to\\my\\songbird\\db");

    // Create database wrapper instance
    SongbirdDb songbirdDb = new SongbirdDb(file.getAbsolutePath());

    // Query all user playlists
    List<SimpleMediaList> playlists;
    try {
        playlists = songbirdDb.getPlayLists(true, true);
        for (SimpleMediaList simpleMediaList : playlists) {
            System.out.println(simpleMediaList.getList().getProperty(
                    Property.PROP_MEDIA_LIST_NAME));
        }
    } catch (SQLException e) {
        // TODO handle error here
        throw e;
    }