# API Endpoint Requirements for Bolt Themes

## URL
`https://extensions.bolt.cm/search.json`

## Parameter
- order
- type

## Current Used URL with Parameters
`https://extensions.bolt.cm/search.json?order=date&type=bolt-theme`

## Expected Behaviour

It returns an array of packages with the type `bolt-theme`, sort by date (DESC - newest first)

## Example JSON of One Item

```
{
   "id":"72c45073-15ef-11e6-bf25-14cdca8e654f",
   "title":"Ion Theme",
   "source":"https:\/\/github.com\/nestordedios\/bolt-theme-ion",
   "name":"nestordedios\/bolt-theme-ion",
   "keywords":[
      "theme",
      "ion",
      "responsive",
      "awesome",
      "template",
      "business",
      "modern"
   ],
   "type":"bolt-theme",
   "description":"A crisp, modern responsive template built with a business-y slant.",
   "documentation":null,
   "approved":true,
   "versions":{
      "2":"v1.0",
      "3":"v2.0"
   },
   "created":{
      "date":"2016-05-09 16:07:54.000000",
      "timezone_type":3,
      "timezone":"UTC"
   },
   "updated":{
      "dev":{
         "date":"2016-05-24 20:39:11.000000",
         "timezone_type":3,
         "timezone":"UTC"
      },
      "stable":{
         "date":"2016-05-24 20:39:11.000000",
         "timezone_type":3,
         "timezone":"UTC"
      }
   },
   "authors":[
      "Nestor de Dios Fernandez",
      "TEMPLATED"
   ],
   "user":{
      "id":"d73740f5-9a5f-11e5-80fc-0cb15287b0da",
      "username":"nestordedios",
      "name":"Nestor",
      "email_hash":{
         "type":"md5",
         "hash":"f4c718f76d411cea8341ce8cc0334d26"
      }
   },
   "screenshots":[
      "screenshots\/screenshot1.png",
      "screenshots\/screenshot2.png",
      "screenshots\/screenshot3.png",
      "screenshots\/screenshot4.png",
      "screenshots\/screenshot5.png",
      "screenshots\/screenshot6.png",
      "screenshots\/screenshot7.png"
   ],
   "icon":null,
   "support":{
      "issues":"https:\/\/github.com\/nestordedios\/bolt-theme-ion\/issues",
      "source":"https:\/\/github.com\/nestordedios\/bolt-theme-ion\/tree\/v2.0"
   }
}
```