# Table of Contents
[Overview](#overview)

[TEI Header: `<teiHeader>`](#tei-header)

* [`<fileDesc>`](#filedesc)
* [`<titleStmt>`](#titlestmt)
* [`<editionStmt>`](#editionstmt)
* [`<publicationStmt>`](#publicationstmt)
* [`<sourceDesc>`](#sourcedesc)

[Body of the Text: `<body>`](#body-of-the-text)

* [`<listPerson>`](#listPerson)
* [`<person>`](#person)
* [`<persName>`](#persName)
* [`<death>`](#death)
* [`<listEvent>`](#listevent)
* [`<bibl>`](#bibl)
* [`<listRelation>`](#listRelation)


# Overview
The _List of Lynching Victims in Texas_ is a TEI Encoding of a number of ethnic Mexican men who were lynched in Texas in the nineteenth century. For each individual, there is a brief description of who they were - if available - when they died, where they died, and an overall narrative of the lynching. Each individual record is encapsulated in a `<person>` element within a `<listPerson>` element within the `<listPlace>`within the `<body>` of the TEI document. The majority of the content in the `<teiHeader>` is standard across the field, but some elements are specific to this TEI encoding. 

***

# The TEI Header
The `<teiHeader>` is a mandatory element of every TEI file. It encodes important information about the process which created this file. This `<teiHeader>` element contains a `<fileDesc>` element, describing information about the creation of the file.

#### `<fileDesc>`
This `<fileDesc>` element contains a `<titleStmt>`, a `<publicationStmt>`, and a `<sourceDesc>`.

#### `<titleStmt>`
The purpose of the title statement `<titleStmt>` is to provide the title of the encoding.  The `<titleStmt>` must contain a `<title>` element which contains the title for this place. In particular, this project also differentiates between the main title and the subtitle. Thus, the `<title>`s for this project are:

```
<title type="main">List of Lynching Victims in Texas</title>
   <title type="sub">A TEI Encoding</title>
```

#### `<publicationStmt>`
The `<publicationStmt>` is to identify who is responsible for publishing this information, when and where the information was published, and identify the use license. Here is the complete example:

```
<publicationStmt>
              <publisher>Leslie A. Davila</publisher>
              <pubPlace>College Station, TX</pubPlace>
              <date when="2019">2019</date>
              <availability>
                 <licence target="http://creativecommons.org/licenses/by/3.0/">
                    <p>
                       Distributed under a Creative Commons Attribution 3.0 Unported License.
                    </p>
                 </licence>
              </availability>
           </publicationStmt>
```

#### `<sourceDesc>`
The `<sourceDesc>` element indicates the source of the text which is encoded in this file, for library cataloging among other uses.  
```
<sourceDesc>
 	<p>Born Digital.</p>
</sourceDesc>
```

***

# Body of the Text 

#### [`<listPerson>`]
The [`<listPerson>`] element resides inside the [`<body>`] element. Each [`<listPerson>`] contains a description meant to provide information about each individual within the list of lynching victims. 

#### [`<person>`]
The [`<person>`] element can be found under certain [`<listPerson>`] elements. The [`<person>`] element provides information about an identifiable individual. In each [`<person>`] element has a place for an @xml:id attribute, which means to label each individual. 

#### [`<personGrp>`]
The [`<personGrp>`] element can be found under certain [`<personGrp>`] elements. The [`<personGrp>`] element describes groups of individuals treated as single persons. Each [`<personGrp>`] element has a place for an @xml:id attribute, which means to label each group.

#### [`<persName>`]
The [`<persName>`] element is found under every [`<person>`] and [`<personGrp>`] elements. It contains the proper name of the person, including as much information about the person's name as possible. In case there is no name found, the individual is marked as unknown. In the case of the groups, the [`<persName>`] marks the entire group as if an individual.  For example: 
```
<persName xml:id="JuanCGuerra-name1">Juan Chapa Guerra</persName>
<persName xml:id="Anon-01-name1">Unknown</persName>
<persName xml:id="AnonGrp-01-name1">Group of 6 Unknown Mexicans</persName>

```
#### [`<death>`]
The [`<death>`] element is found in every [`<listPerson>`] element. It contains information about the date and place of the lynching. In each [`<death>`] element, one can find a [`<location>`] element, a [`<date>`] element, and a [`<placeName>`] element. Some [`<death>`] elements will also contain a [`<measure>`] element. [`<location>`] defines the location of the place. [`<date>`] contains a date in any format. [`<placeName>`] encloses an absolute or relative place name. [`<measure>`], when used, showcases the approximity of [`<placeName>`] in the case that the lynchings occurred outside of the [`<placeName>`]. The [`<death>`] section might look like:
```
<death>
       <date when="1850-01">Jan. 1850</date>
       <location>
            <measure>Near</measure>
            <placeName ref="Bville">Brownsville</placeName>
        </location>.
</death>

```
#### [`<listEvent>`]
The [`<listEvent>`] element contains a list of descriptions, each providing information about a specific event. In each [`<listEvent>`], there is an [`<event>`] and a [`<desc>`] element. The [`<event>`] element contains data relating to any kind of significant event. [`<desc>`] provides a brief description of the event, containing a [`<persName>`] and a [`<date>`], as well as what the individuals or the groups were charged with and how they were lynched. A [`<listEvent>`], utilized in this List of Lynching VIctims, would look like:
```
<listEvent>
     <event>
         <desc>
             <persName ref="#JuanCGuerra">Juan Chapa Guerra</persName> was lynched on <date when="1850-01">Jan. 1850</date> near <location><placeName ref="Bville">Brownsville</placeName></location>. He was charged with theft. He was whipped and then killed by a small group of men under mistaken impression that he was Juan Chapa Garcia.
         </desc>
     </event>
</listEvent>

```

#### [`<bibl>`]
The `<bibl>` elements indicate bibliographic items cited elsewhere. Each `<bibl>` is accompanied by a separating @xml:id attribute to differentiate between them. Included in every `<bibl>` is a `<title>` element which describes the title for any kind of work, in this case, the sources that reported the lynchings. A typical `<bibl>` will look like this:
```
<title>New York Times</title>, <date when="1852-05-13">13 May 1852</date>

```
#### [`<listRelation>`]
A [`<listRelation>`] is used to provide information about relationships between the people lynched; for this list, it means that the group was lynched together. It is only used to describe the relation.
```
<listRelation>
     <relation name="memberOf" active="#Anon-02 #Anon-03 #Anon-04 #Anon-05 #Anon-06 #Anon-07" passive="AnonGrp-01">
             <desc>
                 <persName xml:id="AnonGrp-01-name2">Unknown 02</persName>, <persName xml:id="AnonGrp-01-name3">Unknown 03</persName>, <persName xml:id="AnonGrp-01-name4">Unknown 04</persName>, <persName xml:id="AnonGrp-01-name5">Unknown 05</persName>, <persName xml:id="AnonGrp-01-name6">Unknown 06</persName>, and <persName xml:id="AnonGrp-01-name7">Unknown 07</persName> were in a <persName xml:id="AnonGrp-001-name1">group of 6 Unknown Mexicans</persName> lynched on <date when="1852-04">Apr. 1852</date>.
             </desc>
     </relation>
</listRelation>

```


# Attribution
This encoding manual was adapted from the one provided by Thomas A. Carlson. Leslie A. Davila has made revisions to appropriate it for the List of Lynching Victims in Texas and encoded it in Markdown. This work is licensed under a Creative Commons Attribution 3.0 Unported License. Copyright Leslie A. Davila, 2019. 
