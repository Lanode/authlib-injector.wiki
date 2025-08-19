# Manual Download
The latest version of authlib-injector can be downloaded directly from [authlib-injector.yushi.moe](https://authlib-injector.yushi.moe/).

# Download API
The authlib-injector project provides a set of APIs for downloading authlib-injector artifacts. The API entry point is [`https://authlib-injector.yushi.moe/`](https://authlib-injector.yushi.moe/).

## Get Version List
`GET /artifacts.json`

Response format:
```javascript
{
	"latest_build_number": Latest build number,
	"artifacts": [ // Version information
		{
			"build_number": Build number of this version,
			"version": "Version number of this release"
		}
		// ,... (may contain more)
	]
}
```

## Get Specific Version
`GET /artifact/{build_number}.json`

The `{build_number}` parameter in the URL represents the build number.

Response format:
```javascript
{
	"build_number": Build number of this version,
	"version": "Version number of this release",
	"download_url": "Download URL for this version of authlib-injector",
	"checksums": { // Checksums
		"sha256": "SHA-256 checksum"
	}
}
```

## Get Latest Version
`GET /artifact/latest.json`

Response format is [same as above](#get-specific-version). If you only need the latest version, this API is sufficient.

## BMCLAPI Mirror
> When using BMCLAPI, please comply with [BMCLAPI's terms](https://bmclapidoc.bangbang93.com/#api-_).

BMCLAPI provides a [mirror](https://bmclapidoc.bangbang93.com/#api-Mirrors-Mirrors_authlib_injector) for this download API, with the entry point at [`https://bmclapi2.bangbang93.com/mirrors/authlib-injector/`](https://bmclapi2.bangbang93.com/mirrors/authlib-injector/).
