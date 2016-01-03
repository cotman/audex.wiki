Welcome to the audex wiki!

# Bing image search example (unfortunately php)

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
            $url = $result->MediaUrl;
            $thumbnail = $result->Thumbnail->MediaUrl;

            echo "URL: $url\n";
            echo "THUMBNAIL: $thumbnail\n";
        }
    ?>
