Hola Studio提供多套资源的配置方法，解决在多语言，不同分辨率，不同密度的设备下使用不同的资源。
你可以从“选项”——“项目设置”——“资源配置”中进行配置，这是一个json格式的配置清单。

一般来说，如果你只有一套资源，则不用修改配置文件里面的任何信息，保持默认的就好。

举例，现有一个项目分别为两种不同屏幕尺寸，不同语言，和不同的density配置了一些资源，目录如下：

```bash
 .
 ├── 640x960
 │   └── bg.jpg
 ├── 768x1024
 │   └── bg.jpg
 ├── en
 │   └── lang.png
 ├── hdpi
 │   └── dpi.jpg
 ├── xhdpi
 │   └── dpi.jpg
 └── zh
     └── lang.png
```

那么这个项目的典型的资源配置清单如下：

```javascript
{
    "assets": {
        "sizes": [
            "768x1024",
            "640x960"
        ],
        "densities": [
            "hdpi",
            "xhdpi"
         ],
        "languages": [
            "en",
            "zh"
        ]
    },
    "design": {
        "size": "640x960",
        "density": "xhdpi",
        "language": "en"
    },
    "map": {
        "size": {
            "1920x1080": "768x1024",
            "1280x720": "768x1024",
            "480x800": "640x960",
            "480x960": "640x960",
            "640x960": "640x960"
        },
        "density": {
            "ldpi": "hdpi",
            "mdpi": "hdpi",
            "xhdpi": "xhdpi",
            "xxhdpi": "xhdpi"
        },
        "language": {
            "en": "en",
            "zh": "zh",
            "jp": "en"
        }
    }
}

```

**上面的配置列表中的几个字段解释：**

* sizes：不同屏幕尺寸的资源目录。
* densities: 不同dpi的资源目录。
* languages：不同语言的资源目录。
* assets： 云存储服务器上实际存放的资源目录。
* design： 当前项目设计使用的资源目录。
* map：资源匹配规则。

需要注意的是，在不同目录下的资源目录结构，要保持一致。

以下是各个字段的可选项，这些选项可以自行添加。

**density可选项：**
*  ldpi   // 80
*  mdpi   //160
*  hdpi   // 240
*  xhdpi  //350
*  xxhdpi //450

**size 选项：**
* 768x1024 //ipad, ipad mini
* 640x960  //iphone4
* 640x1136 //iphone5
* 750x1254 //iphone6
* 828x1472 //iphone6p
* 800x1280 //nexus 10
* 384x567  //nexus 4
* 360x567  //nexus 5
* 412x659  //nexus 6
* 600x960  //nexus 7
* 360x640  //samsung note3, note2, s3, s4


language 选项：
可以是en，代表整个英语区。
或者en-US，代表美国英语。
以下列表供参考：
```javascript
{name:"aa-DJ",language:"Afar",country:"Djibouti",lang:"aa",cn:"DJ"},
{name:"aa-ER",language:"Afar",country:"Eritrea",lang:"aa",cn:"ER"},
{name:"aa-ET",language:"Afar",country:"Ethiopia",lang:"aa",cn:"ET"},
{name:"af-ZA",language:"Afrikaans",country:"South Africa",lang:"af",cn:"ZA"},
{name:"am-ET",language:"Amharic",country:"Ethiopia",lang:"am",cn:"ET"},
{name:"an-ES",language:"Aragonese",country:"Spain",lang:"an",cn:"ES"},
{name:"ar-AE",language:"Arabic",country:"United Arab Emirates",lang:"ar",cn:"AE"},
{name:"ar-BH",language:"Arabic",country:"Bahrain",lang:"ar",cn:"BH"},
{name:"ar-DZ",language:"Arabic",country:"Algeria",lang:"ar",cn:"DZ"},
{name:"ar-EG",language:"Arabic",country:"Egypt",lang:"ar",cn:"EG"},
{name:"ar-IN",language:"Arabic",country:"India",lang:"ar",cn:"IN"},
{name:"ar-IQ",language:"Arabic",country:"Iraq",lang:"ar",cn:"IQ"},
{name:"ar-JO",language:"Arabic",country:"Jordan",lang:"ar",cn:"JO"},
{name:"ar-KW",language:"Arabic",country:"Kuwait",lang:"ar",cn:"KW"},
{name:"ar-LB",language:"Arabic",country:"Lebanon",lang:"ar",cn:"LB"},
{name:"ar-LY",language:"Arabic",country:"Libyan Arab Jamahiriya",lang:"ar",cn:"LY"},
{name:"ar-MA",language:"Arabic",country:"Morocco",lang:"ar",cn:"MA"},
{name:"ar-OM",language:"Arabic",country:"Oman",lang:"ar",cn:"OM"},
{name:"ar-QA",language:"Arabic",country:"Qatar",lang:"ar",cn:"QA"},
{name:"ar-SA",language:"Arabic",country:"Saudi Arabia",lang:"ar",cn:"SA"},
{name:"ar-SD",language:"Arabic",country:"Sudan",lang:"ar",cn:"SD"},
{name:"ar-SY",language:"Arabic",country:"Syrian Arab Republic",lang:"ar",cn:"SY"},
{name:"ar-TN",language:"Arabic",country:"Tunisia",lang:"ar",cn:"TN"},
{name:"ar-YE",language:"Arabic",country:"Yemen",lang:"ar",cn:"YE"},
{name:"as-IN",language:"Assamese",country:"India",lang:"as",cn:"IN"},
{name:"ast-ES",language:"Asturian",country:"Spain",lang:"ast",cn:"ES"},
{name:"az-AZ",language:"Azerbaijani",country:"Azerbaijan",lang:"az",cn:"AZ"},
{name:"be-BY",language:"Byelorussian",country:"Belarus",lang:"be",cn:"BY"},
{name:"ber-DZ",language:"Berber",country:"Algeria",lang:"ber",cn:"DZ"},
{name:"ber-MA",language:"Berber",country:"Morocco",lang:"ber",cn:"MA"},
{name:"bg-BG",language:"Bulgarian",country:"Bulgaria",lang:"bg",cn:"BG"},
{name:"bn-BD",language:"Bengali/Bangla",country:"Bangladesh",lang:"bn",cn:"BD"},
{name:"bn-IN",language:"Bengali/Bangla",country:"India",lang:"bn",cn:"IN"},
{name:"bo-CN",language:"Tibetan",country:"China",lang:"bo",cn:"CN"},
{name:"bo-IN",language:"Tibetan",country:"India",lang:"bo",cn:"IN"},
{name:"br-FR",language:"Breton",country:"France",lang:"br",cn:"FR"},
{name:"bs-BA",language:"Bosnian",country:"Bosnia And Herzegovina",lang:"bs",cn:"BA"},
{name:"byn-ER",language:"Bilin",country:"Eritrea",lang:"byn",cn:"ER"},
{name:"ca-AD",language:"Catalan",country:"Andorra",lang:"ca",cn:"AD"},
{name:"ca-ES",language:"Catalan",country:"Spain",lang:"ca",cn:"ES"},
{name:"ca-FR",language:"Catalan",country:"France",lang:"ca",cn:"FR"},
{name:"ca-IT",language:"Catalan",country:"Italy",lang:"ca",cn:"IT"},
{name:"crh-UA",language:"Crimean Tatar",country:"Ukraine",lang:"crh",cn:"UA"},
{name:"cs-CZ",language:"Czech",country:"Czech Republic",lang:"cs",cn:"CZ"},
{name:"csb-PL",language:"Kashubian",country:"Poland",lang:"csb",cn:"PL"},
{name:"cy-GB",language:"Welsh",country:"United Kingdom",lang:"cy",cn:"GB"},
{name:"da-DK",language:"Danish",country:"Denmark",lang:"da",cn:"DK"},
{name:"de-AT",language:"German",country:"Austria",lang:"de",cn:"AT"},
{name:"de-BE",language:"German",country:"Belgium",lang:"de",cn:"BE"},
{name:"de-CH",language:"German",country:"Switzerland",lang:"de",cn:"CH"},
{name:"de-DE",language:"German",country:"Germany",lang:"de",cn:"DE"},
{name:"de-LI",language:"German",country:"Liechtenstein",lang:"de",cn:"LI"},
{name:"de-LU",language:"German",country:"Luxembourg",lang:"de",cn:"LU"},
{name:"dv-MV",language:"Dhivehi",country:"Maldives",lang:"dv",cn:"MV"},
{name:"dz-BT",language:"Bhutani",country:"Bhutan",lang:"dz",cn:"BT"},
{name:"el-CY",language:"Greek",country:"Cyprus",lang:"el",cn:"CY"},
{name:"el-GR",language:"Greek",country:"Greece",lang:"el",cn:"GR"},
{name:"en-AG",language:"English",country:"Antigua And Barbuda",lang:"en",cn:"AG"},
{name:"en-AU",language:"English",country:"Australia",lang:"en",cn:"AU"},
{name:"en-BW",language:"English",country:"Botswana",lang:"en",cn:"BW"},
{name:"en-CA",language:"English",country:"Canada",lang:"en",cn:"CA"},
{name:"en-DK",language:"English",country:"Denmark",lang:"en",cn:"DK"},
{name:"en-GB",language:"English",country:"United Kingdom",lang:"en",cn:"GB"},
{name:"en-HK",language:"English",country:"Hong Kong",lang:"en",cn:"HK"},
{name:"en-IE",language:"English",country:"Ireland",lang:"en",cn:"IE"},
{name:"en-IN",language:"English",country:"India",lang:"en",cn:"IN"},
{name:"en-NG",language:"English",country:"Nigeria",lang:"en",cn:"NG"},
{name:"en-NZ",language:"English",country:"New Zealand",lang:"en",cn:"NZ"},
{name:"en-PH",language:"English",country:"Philippines",lang:"en",cn:"PH"},
{name:"en-SG",language:"English",country:"Singapore",lang:"en",cn:"SG"},
{name:"en-US",language:"English",country:"United States",lang:"en",cn:"US"},
{name:"en-ZA",language:"English",country:"South Africa",lang:"en",cn:"ZA"},
{name:"en-ZW",language:"English",country:"Zimbabwe",lang:"en",cn:"ZW"},
{name:"eo",language:"Esperanto",country:"eo",lang:"",cn:""},
{name:"es-AR",language:"Spanish",country:"Argentina",lang:"es",cn:"AR"},
{name:"es-BO",language:"Spanish",country:"Bolivia",lang:"es",cn:"BO"},
{name:"es-CL",language:"Spanish",country:"Chile",lang:"es",cn:"CL"},
{name:"es-CO",language:"Spanish",country:"Colombia",lang:"es",cn:"CO"},
{name:"es-CR",language:"Spanish",country:"Costa Rica",lang:"es",cn:"CR"},
{name:"es-DO",language:"Spanish",country:"Dominican Republic",lang:"es",cn:"DO"},
{name:"es-EC",language:"Spanish",country:"Ecuador",lang:"es",cn:"EC"},
{name:"es-ES",language:"Spanish",country:"Spain",lang:"es",cn:"ES"},
{name:"es-GT",language:"Spanish",country:"Guatemala",lang:"es",cn:"GT"},
{name:"es-HN",language:"Spanish",country:"Honduras",lang:"es",cn:"HN"},
{name:"es-MX",language:"Spanish",country:"Mexico",lang:"es",cn:"MX"},
{name:"es-NI",language:"Spanish",country:"Nicaragua",lang:"es",cn:"NI"},
{name:"es-PA",language:"Spanish",country:"Panama",lang:"es",cn:"PA"},
{name:"es-PE",language:"Spanish",country:"Peru",lang:"es",cn:"PE"},
{name:"es-PR",language:"Spanish",country:"Puerto Rico",lang:"es",cn:"PR"},
{name:"es-PY",language:"Spanish",country:"Paraguay",lang:"es",cn:"PY"},
{name:"es-SV",language:"Spanish",country:"El Salvador",lang:"es",cn:"SV"},
{name:"es-US",language:"Spanish",country:"United States",lang:"es",cn:"US"},
{name:"es-UY",language:"Spanish",country:"Uruguay",lang:"es",cn:"UY"},
{name:"es-VE",language:"Spanish",country:"Venezuela",lang:"es",cn:"VE"},
{name:"et-EE",language:"Estonian",country:"Estonia",lang:"et",cn:"EE"},
{name:"eu-ES",language:"Basque",country:"Spain",lang:"eu",cn:"ES"},
{name:"eu-FR",language:"Basque",country:"France",lang:"eu",cn:"FR"},
{name:"fa-IR",language:"Persian",country:"Iran, Islamic Republic Of",lang:"fa",cn:"IR"},
{name:"fi-FI",language:"Finnish",country:"Finland",lang:"fi",cn:"FI"},
{name:"fil-PH",language:"Filipino",country:"Philippines",lang:"fil",cn:"PH"},
{name:"fo-FO",language:"Faeroese",country:"Faroe Islands",lang:"fo",cn:"FO"},
{name:"fr-BE",language:"French",country:"Belgium",lang:"fr",cn:"BE"},
{name:"fr-CA",language:"French",country:"Canada",lang:"fr",cn:"CA"},
{name:"fr-CH",language:"French",country:"Switzerland",lang:"fr",cn:"CH"},
{name:"fr-FR",language:"French",country:"France",lang:"fr",cn:"FR"},
{name:"fr-LU",language:"French",country:"Luxembourg",lang:"fr",cn:"LU"},
{name:"fur-IT",language:"Friulian",country:"Italy",lang:"fur",cn:"IT"},
{name:"fy-DE",language:"Frisian",country:"Germany",lang:"fy",cn:"DE"},
{name:"fy-NL",language:"Frisian",country:"Netherlands",lang:"fy",cn:"NL"},
{name:"ga-IE",language:"Irish",country:"Ireland",lang:"ga",cn:"IE"},
{name:"gd-GB",language:"Scots/Gaelic",country:"United Kingdom",lang:"gd",cn:"GB"},
{name:"gez-ER",language:"Geez",country:"Eritrea",lang:"gez",cn:"ER"},
{name:"gez-ET",language:"Geez",country:"Ethiopia",lang:"gez",cn:"ET"},
{name:"gl-ES",language:"Galician",country:"Spain",lang:"gl",cn:"ES"},
{name:"gu-IN",language:"Gujarati",country:"India",lang:"gu",cn:"IN"},
{name:"gv-GB",language:"Manx",country:"United Kingdom",lang:"gv",cn:"GB"},
{name:"ha-NG",language:"Hausa",country:"Nigeria",lang:"ha",cn:"NG"},
{name:"he-IL",language:"Hebrew",country:"Israel",lang:"he",cn:"IL"},
{name:"hi-IN",language:"Hindi",country:"India",lang:"hi",cn:"IN"},
{name:"hne-IN",language:"Chhattisgarhi",country:"India",lang:"hne",cn:"IN"},
{name:"hr-HR",language:"Croatian",country:"Croatia",lang:"hr",cn:"HR"},
{name:"hsb-DE",language:"Upper Sorbian",country:"Germany",lang:"hsb",cn:"DE"},
{name:"ht-HT",language:"Haitian",country:"Haiti",lang:"ht",cn:"HT"},
{name:"hu-HU",language:"Hungarian",country:"Hungary",lang:"hu",cn:"HU"},
{name:"hy-AM",language:"Armenian",country:"Armenia",lang:"hy",cn:"AM"},
{name:"ia",language:"Interlingua",country:"ia",lang:"",cn:""},
{name:"id-ID",language:"Indonesian",country:"Indonesia",lang:"id",cn:"ID"},
{name:"ig-NG",language:"Igbo",country:"Nigeria",lang:"ig",cn:"NG"},
{name:"ik-CA",language:"Inupiak",country:"Canada",lang:"ik",cn:"CA"},
{name:"is-IS",language:"Icelandic",country:"Iceland",lang:"is",cn:"IS"},
{name:"it-CH",language:"Italian",country:"Switzerland",lang:"it",cn:"CH"},
{name:"it-IT",language:"Italian",country:"Italy",lang:"it",cn:"IT"},
{name:"iu-CA",language:"Inuktitut",country:"Canada",lang:"iu",cn:"CA"},
{name:"iw-IL",language:"Hebrew",country:"Israel",lang:"iw",cn:"IL"},
{name:"ja-JP",language:"Japanese",country:"Japan",lang:"ja",cn:"JP"},
{name:"ka-GE",language:"Georgian",country:"Georgia",lang:"ka",cn:"GE"},
{name:"kk-KZ",language:"Kazakh",country:"Kazakhstan",lang:"kk",cn:"KZ"},
{name:"kl-GL",language:"Greenlandic",country:"Greenland",lang:"kl",cn:"GL"},
{name:"km-KH",language:"Cambodian",country:"Cambodia",lang:"km",cn:"KH"},
{name:"kn-IN",language:"Kannada",country:"India",lang:"kn",cn:"IN"},
{name:"ko-KR",language:"Korean",country:"Korea, Republic Of",lang:"ko",cn:"KR"},
{name:"ks-IN",language:"Kashmiri",country:"India",lang:"ks",cn:"IN"},
{name:"ku-TR",language:"Kurdish",country:"Turkey",lang:"ku",cn:"TR"},
{name:"kw-GB",language:"Cornish",country:"United Kingdom",lang:"kw",cn:"GB"},
{name:"ky-KG",language:"Kirghiz",country:"Kyrgyzstan",lang:"ky",cn:"KG"},
{name:"lg-UG",language:"Ganda",country:"Uganda",lang:"lg",cn:"UG"},
{name:"li-BE",language:"Limburgan",country:"Belgium",lang:"li",cn:"BE"},
{name:"li-NL",language:"Limburgan",country:"Netherlands",lang:"li",cn:"NL"},
{name:"lo-LA",language:"Laothian",country:"Lao People's Democratic Republic",lang:"lo",cn:"LA"},
{name:"lt-LT",language:"Lithuanian",country:"Lithuania",lang:"lt",cn:"LT"},
{name:"lv-LV",language:"Latvian/Lettish",country:"Latvia",lang:"lv",cn:"LV"},
{name:"mai-IN",language:"Maithili",country:"India",lang:"mai",cn:"IN"},
{name:"mg-MG",language:"Malagasy",country:"Madagascar",lang:"mg",cn:"MG"},
{name:"mi-NZ",language:"Maori",country:"New Zealand",lang:"mi",cn:"NZ"},
{name:"mk-MK",language:"Macedonian",country:"Macedonia, The Former Yugoslav Republic Of mk",lang:"MK",cn:""},
{name:"ml-IN",language:"Malayalam",country:"India",lang:"ml",cn:"IN"},
{name:"mn-MN",language:"Mongolian",country:"Mongolia",lang:"mn",cn:"MN"},
{name:"mr-IN",language:"Marathi",country:"India",lang:"mr",cn:"IN"},
{name:"ms-MY",language:"Malay",country:"Malaysia",lang:"ms",cn:"MY"},
{name:"mt-MT",language:"Maltese",country:"Malta",lang:"mt",cn:"MT"},
{name:"my-MM",language:"Burmese",country:"Myanmar",lang:"my",cn:"MM"},
{name:"nb-NO",language:"Norwegian Bokmål",country:"Norway",lang:"nb",cn:"NO"},
{name:"nds-DE",language:"Low German",country:"Germany",lang:"nds",cn:"DE"},
{name:"nds-NL",language:"Low German",country:"Netherlands",lang:"nds",cn:"NL"},
{name:"ne-NP",language:"Nepali",country:"Nepal",lang:"ne",cn:"NP"},
{name:"nl-AW",language:"Dutch",country:"Aruba",lang:"nl",cn:"AW"},
{name:"nl-BE",language:"Dutch",country:"Belgium",lang:"nl",cn:"BE"},
{name:"nl-NL",language:"Dutch",country:"Netherlands",lang:"nl",cn:"NL"},
{name:"nn-NO",language:"Norwegian Nynorsk",country:"Norway",lang:"nn",cn:"NO"},
{name:"no-NO",language:"Norwegian",country:"Norway",lang:"no",cn:"NO"},
{name:"nr-ZA",language:"South Ndebele",country:"South Africa",lang:"nr",cn:"ZA"},
{name:"nso-ZA",language:"Pedi",country:"South Africa",lang:"nso",cn:"ZA"},
{name:"oc-FR",language:"Occitan",country:"France",lang:"oc",cn:"FR"},
{name:"om-ET",language:"(Afan)/Oromoor/Oriya Ethiopia",country:"om",lang:"ET",cn:""},
{name:"om-KE",language:"(Afan)/Oromoor/Oriya Kenya",country:"om",lang:"KE",cn:""},
{name:"or-IN",language:"Oriya",country:"India",lang:"or",cn:"IN"},
{name:"pa-IN",language:"Punjabi",country:"India",lang:"pa",cn:"IN"},
{name:"pa-PK",language:"Punjabi",country:"Pakistan",lang:"pa",cn:"PK"},
{name:"pap-AN",language:"Papiamento",country:"Netherlands Antilles",lang:"pap",cn:"AN"},
{name:"pl-PL",language:"Polish",country:"Poland",lang:"pl",cn:"PL"},
{name:"ps-AF",language:"Pashto/Pushto",country:"Afghanistan",lang:"ps",cn:"AF"},
{name:"pt-BR",language:"Portuguese",country:"Brazil",lang:"pt",cn:"BR"},
{name:"pt-PT",language:"Portuguese",country:"Portugal",lang:"pt",cn:"PT"},
{name:"ro-RO",language:"Romanian",country:"Romania",lang:"ro",cn:"RO"},
{name:"ru-RU",language:"Russian",country:"Russian Federation",lang:"ru",cn:"RU"},
{name:"ru-UA",language:"Russian",country:"Ukraine",lang:"ru",cn:"UA"},
{name:"rw-RW",language:"Kinyarwanda",country:"Rwanda",lang:"rw",cn:"RW"},
{name:"sa-IN",language:"Sanskrit",country:"India",lang:"sa",cn:"IN"},
{name:"sc-IT",language:"Sardinian",country:"Italy",lang:"sc",cn:"IT"},
{name:"sd-IN",language:"Sindhi",country:"India",lang:"sd",cn:"IN"},
{name:"se-NO",language:"Northern Sami",country:"Norway",lang:"se",cn:"NO"},
{name:"shs-CA",language:"Shuswap",country:"Canada",lang:"shs",cn:"CA"},
{name:"si-LK",language:"Singhalese",country:"Sri Lanka",lang:"si",cn:"LK"},
{name:"sid-ET",language:"Sidamo",country:"Ethiopia",lang:"sid",cn:"ET"},
{name:"sk-SK",language:"Slovak",country:"Slovakia",lang:"sk",cn:"SK"},
{name:"sl-SI",language:"Slovenian",country:"Slovenia",lang:"sl",cn:"SI"},
{name:"so-DJ",language:"Somali",country:"Djibouti",lang:"so",cn:"DJ"},
{name:"so-ET",language:"Somali",country:"Ethiopia",lang:"so",cn:"ET"},
{name:"so-KE",language:"Somali",country:"Kenya",lang:"so",cn:"KE"},
{name:"so-SO",language:"Somali",country:"Somalia",lang:"so",cn:"SO"},
{name:"sq-AL",language:"Albanian",country:"Albania",lang:"sq",cn:"AL"},
{name:"sr-CS",language:"Serbian",country:"Serbia And Montenegro",lang:"sr",cn:"CS"},
{name:"sr-ME",language:"Serbian",country:"sr",lang:"ME",cn:""},
{name:"sr-RS",language:"Serbian",country:"sr",lang:"RS",cn:""},
{name:"sr-YU",language:"Serbian",country:"sr",lang:"YU",cn:""},
{name:"ss-ZA",language:"Siswati",country:"South Africa",lang:"ss",cn:"ZA"},
{name:"st-ZA",language:"Sesotho",country:"South Africa",lang:"st",cn:"ZA"},
{name:"sv-FI",language:"Swedish",country:"Finland",lang:"sv",cn:"FI"},
{name:"sv-SE",language:"Swedish",country:"Sweden",lang:"sv",cn:"SE"},
{name:"ta-IN",language:"Tamil",country:"India",lang:"ta",cn:"IN"},
{name:"te-IN",language:"Tegulu",country:"India",lang:"te",cn:"IN"},
{name:"tg-TJ",language:"Tajik",country:"Tajikistan",lang:"tg",cn:"TJ"},
{name:"th-TH",language:"Thai",country:"Thailand",lang:"th",cn:"TH"},
{name:"ti-ER",language:"Tigrinya",country:"Eritrea",lang:"ti",cn:"ER"},
{name:"ti-ET",language:"Tigrinya",country:"Ethiopia",lang:"ti",cn:"ET"},
{name:"tig-ER",language:"Tigre",country:"Eritrea",lang:"tig",cn:"ER"},
{name:"tk-TM",language:"Turkmen",country:"Turkmenistan",lang:"tk",cn:"TM"},
{name:"tl-PH",language:"Tagalog",country:"Philippines",lang:"tl",cn:"PH"},
{name:"tn-ZA",language:"Setswana",country:"South Africa",lang:"tn",cn:"ZA"},
{name:"tr-CY",language:"Turkish",country:"Cyprus",lang:"tr",cn:"CY"},
{name:"tr-TR",language:"Turkish",country:"Turkey",lang:"tr",cn:"TR"},
{name:"ts-ZA",language:"Tsonga",country:"South Africa",lang:"ts",cn:"ZA"},
{name:"tt-RU",language:"Tatar",country:"Russian Federation",lang:"tt",cn:"RU"},
{name:"ug-CN",language:"Uighur",country:"China",lang:"ug",cn:"CN"},
{name:"uk-UA",language:"Ukrainian",country:"Ukraine",lang:"uk",cn:"UA"},
{name:"ur-PK",language:"Urdu",country:"Pakistan",lang:"ur",cn:"PK"},
{name:"uz-UZ",language:"Uzbek",country:"Uzbekistan",lang:"uz",cn:"UZ"},
{name:"ve-ZA",language:"Venda",country:"South Africa",lang:"ve",cn:"ZA"},
{name:"vi-VN",language:"Vietnamese",country:"Viet Nam",lang:"vi",cn:"VN"},
{name:"wa-BE",language:"Walloon",country:"Belgium",lang:"wa",cn:"BE"},
{name:"wo-SN",language:"Wolof",country:"Senegal",lang:"wo",cn:"SN"},
{name:"xh-ZA",language:"Xhosa",country:"South Africa",lang:"xh",cn:"ZA"},
{name:"yi-US",language:"Yiddish",country:"United States",lang:"yi",cn:"US"},
{name:"yo-NG",language:"Yoruba",country:"Nigeria",lang:"yo",cn:"NG"},
{name:"zh-CN",language:"Chinese",country:"China",lang:"zh",cn:"CN"},
{name:"zh-HK",language:"Chinese",country:"Hong Kong",lang:"zh",cn:"HK"},
{name:"zh-SG",language:"Chinese",country:"Singapore",lang:"zh",cn:"SG"},
{name:"zh-TW",language:"Chinese",country:"Taiwan, Province Of China",lang:"zh",cn:"TW"},
{name:"zu-ZA",language:"Zulu",country:"South Africa",lang:"zu",cn:"ZA"}
```


####游戏运行时默认的资源匹配流程：
1、获取runtime时当前设备的density,sizes,language。

2、根据mapp规则进行匹配，如果runtime资源目录能匹配到assets资源目录，则将对应的assets目录设置为mapped资源目录，否则用design资源目录设置为mapped资源目录。

3、为控件用到的每个资源的URL，用mapped资源目录，替换design资源目录。

**如果上述简单的匹配规则不能满足需求，可以重写TRuntimeDocument.prototype.updateAssetsMapRule方法。**