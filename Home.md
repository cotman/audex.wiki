Welcome to the audex wiki!

### Build dependencies

    apt-get install cmake libcdparanoia-dev kdemultimedia-dev libkf5kdelibs4support-dev kdelibs5-dev

### Bing image search example (unfortunately php)

Inspiration for an alternative to the Google API - will require a Bing Dev Account ID.

Purloined from http://stackoverflow.com/questions/10844463/bing-search-api-and-azure

    <?php
        $query = 'potatoes';

        $accountKey = 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX';
        $serviceRootURL =  'https://api.datamarket.azure.com/Bing/Search/';  
        $webSearchURL = $serviceRootURL . 'Image?$format=json&Query=';

        $request = $webSearchURL . "%27" . urlencode( "$query" ) . "%27";

        echo "REQUEST: $request\n";

        $process = curl_init($request);
        curl_setopt($process, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
        curl_setopt($process, CURLOPT_USERPWD,  "$accountKey:$accountKey");
        curl_setopt($process, CURLOPT_TIMEOUT, 30);
        curl_setopt($process, CURLOPT_RETURNTRANSFER, TRUE);
        $response = curl_exec($process);
        $response = json_decode($response);

        foreach( $response->d->results as $result ) {
            $image = $result->MediaUrl;
            $imageWidth = $result->Width;
            $imageHeight = $result->Height;
            $thumbnail = $result->Thumbnail->MediaUrl;
            $thumbnailWidth = $result->Thumbnail->Width;
            $thumbnailHeight = $result->Thumbnail->Height;

            echo "URL: $image $imageWidth x $imageHeight\n";
            echo "THUMBNAIL: $thumbnail $thumbnailWidth x $thumbnailHeight\n";
        }
    ?>
