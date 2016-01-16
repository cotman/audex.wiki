Welcome to the audex wiki!

### Build dependencies

    apt-get install cmake libcdparanoia-dev kdemultimedia-dev libkf5kdelibs4support-dev kdelibs5-dev

### Musicbrainz and coverartarchive image retrieval examples

#### Get the "release-group id" from musicbrainz

    curl -L http://www.musicbrainz.org/ws/2/release/?query=artist:queen+release:jazz | tidy -i -xml | grep "release id"

The will return lots of stuff, but importantly 0 or more of the following:

    <release-group id="9c20e0b0-1a9b-32a8-8402-e8dfb2f9b42a" type="Album">
        <primary-type>Album</primary-type>
    </release-group>

Get a list of all of the "release-group" ids where the type is "Album".

#### Get some cover art urls from the coverartarchive:

For the one that occurs most often:

    curl -L http://coverartarchive.org/release-group/<release-group-id>

This will return the following kind of thing:

	{
	  "images": [
	    {
	      "types": [
		"Front"
	      ],
	      "front": true,
	      "back": false,
	      "edit": 22701293,
	      "image": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457399400.jpg",
	      "comment": "",
	      "approved": true,
	      "thumbnails": {
		"large": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457399400-500.jpg",
		"small": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457399400-250.jpg"
	      },
	      "id": "4457399400"
	    },
	    {
	      "types": [
		"Back"
	      ],
	      "front": false,
	      "back": true,
	      "edit": 22701316,
	      "image": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457403802.jpg",
	      "comment": "",
	      "approved": true,
	      "thumbnails": {
		"large": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457403802-500.jpg",
		"small": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457403802-250.jpg"
	      },
	      "id": "4457403802"
	    },
	    {
	      "types": [
		"Medium"
	      ],
	      "front": false,
	      "back": false,
	      "edit": 22701374,
	      "image": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457406343.jpg",
	      "comment": "",
	      "approved": true,
	      "thumbnails": {
		"large": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457406343-500.jpg",
		"small": "http:\/\/coverartarchive.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814\/4457406343-250.jpg"
	      },
	      "id": "4457406343"
	    }
	  ],
	  "release": "http:\/\/musicbrainz.org\/release\/4c703590-7386-49ee-854a-a4e54ed00814"
	}
