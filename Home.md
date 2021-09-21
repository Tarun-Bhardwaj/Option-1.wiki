<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 1.673 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β31
* Tue Sep 21 2021 02:05:59 GMT-0700 (PDT)
* Source doc: SDC Implementation in SDK
* Tables are currently converted to HTML tables.

WARNING:
You have 5 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 1; ALERTS: 0.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p>
<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Android FHIR SDK Data Capture API

Beta release

Last updated: August 2021

This document tracks the support for the [SDC Specification](http://build.fhir.org/ig/HL7/sdc/index.html) implemented within the SDK (data-capture library) over time. In addition we can use this to prioritise and work on examples using the SDC Library that can be added to the wiki.


# Using the library



* Create a Questionnaire UI
    * Pre-fill 
    * Example controls
    * _Pagination_
* Collect a questionnaire response
    * Show field level validations (displaying error messages)
    * Optionally running validation on submission (validation API WIP)
    * Get QuestionnaireResponse from the library
* (Optional) Extract responses to FHIR resources
    * _DefinitionBased_
    * _StructureMap_


# FHIR Questionnaire


## Questionnaire item support

The following table summarizes the support for the key fields in the questionnaire item element (see [http://build.fhir.org/questionnaire.html](http://build.fhir.org/questionnaire.html) for details).


<table>
  <tr>
   <td>
   </td>
   <td>Support
   </td>
   <td>Notes
   </td>
  </tr>
  <tr>
   <td>linkId
   </td>
   <td>-
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>definition
   </td>
   <td>yes
   </td>
   <td>See definition-based extraction
   </td>
  </tr>
  <tr>
   <td>code
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>prefix
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>text
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>type
   </td>
   <td>yes
   </td>
   <td>See next section
   </td>
  </tr>
  <tr>
   <td>enableWhen
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>enableBehavior
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>disabledDisplay
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>required
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>repeats
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>readOnly
   </td>
   <td>no
   </td>
   <td>See open issue &lt;>
   </td>
  </tr>
  <tr>
   <td>maxLength
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>answerConstraint
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>answerValueSet
   </td>
   <td>WIP
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>answerOption
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>initial
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>item
   </td>
   <td>yes
   </td>
   <td>Nested items
   </td>
  </tr>
</table>



## Questionnaire item type support

The following table summarizes the library's support for questionnaire item types (see [https://www.hl7.org/fhir/valueset-item-type.html](https://www.hl7.org/fhir/valueset-item-type.html) for the value set expansion). To use these types, populate the type field within the questionnaire item.


<table>
  <tr>
   <td>Item type
   </td>
   <td>Support
   </td>
   <td>Notes
   </td>
  </tr>
  <tr>
   <td>Group
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Display
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Question
   </td>
   <td>yes
   </td>
   <td>See sub-types below
   </td>
  </tr>
  <tr>
   <td>Boolean
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Decimal
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Integer
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Date
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Date time
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Time
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>String
   </td>
   <td>yes
   </td>
   <td>Rendered as single-line text box
   </td>
  </tr>
  <tr>
   <td>Text
   </td>
   <td>yes
   </td>
   <td>Rendered as multi-line text box
   </td>
  </tr>
  <tr>
   <td>Url
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Choice
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Open Choice
   </td>
   <td>no
   </td>
   <td>See open issue &lt;>
   </td>
  </tr>
  <tr>
   <td>Attachment
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Reference
   </td>
   <td>no
   </td>
   <td>Rarely rendered as an actual widget
   </td>
  </tr>
  <tr>
   <td>Quantity
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
</table>



# SDC Extensions


## Questionnaire item control support

Amongst SDC advanced rendering extensions (see [http://build.fhir.org/ig/HL7/sdc/rendering.html](http://build.fhir.org/ig/HL7/sdc/rendering.html)), we provide limited support for `itemControl` extensions (see [http://hl7.org/fhir/R4/valueset-questionnaire-item-control.html](http://hl7.org/fhir/R4/valueset-questionnaire-item-control.html) and [https://build.fhir.org/codesystem-questionnaire-item-control.html](https://build.fhir.org/codesystem-questionnaire-item-control.html) for the value set expansion) which allows for the selection of a specific control widget for questionnaire items. See example usage: [http://build.fhir.org/ig/HL7/sdc/examples.html#itemControl](http://build.fhir.org/ig/HL7/sdc/examples.html#itemControl). Please note that item controls are only compatible with certain questionnaire item types (e.g. drop down item control cannot be applied to boolean type questions). This is listed in the `Compatible item type` column in the following table. Unsupported item controls are omitted in the table below.


<table>
  <tr>
   <td>Item control
   </td>
   <td>Compatible item type
   </td>
   <td>Notes
   </td>
  </tr>
  <tr>
   <td>Page
   </td>
   <td>Group
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Auto-complete
   </td>
   <td>Choice
   </td>
   <td>Filter-forward based on inlined answerOptions
   </td>
  </tr>
  <tr>
   <td>Drop down
   </td>
   <td>Choice
   </td>
   <td>Default for 4 or more answer options
   </td>
  </tr>
  <tr>
   <td>Check-box
   </td>
   <td>Choice
   </td>
   <td>Default for repeat answers
   </td>
  </tr>
  <tr>
   <td>Radio Button
   </td>
   <td>Choice
   </td>
   <td>Default for less than 4 answer options
   </td>
  </tr>
  <tr>
   <td>Slider
   </td>
   <td>Integer
   </td>
   <td>WIP
   </td>
  </tr>
</table>



## Value constraint support

The library supports the following value constraints which limit the allowed values for answers. See [http://build.fhir.org/ig/HL7/sdc/behavior.html#value-constraints](http://build.fhir.org/ig/HL7/sdc/behavior.html#value-constraints) for more details and example usage. 


<table>
  <tr>
   <td>Value constraint
   </td>
   <td>Support
   </td>
   <td>Notes
   </td>
  </tr>
  <tr>
   <td>maxLength
   </td>
   <td>yes
   </td>
   <td>Support for string inputs. This is a core element in Questionnaire.
   </td>
  </tr>
  <tr>
   <td>minLength
   </td>
   <td>yes
   </td>
   <td>Support for string inputs
   </td>
  </tr>
  <tr>
   <td>regex
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>minValue
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>maxValue
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>minQuantity
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>maxQuantity
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>maxDecimalPlaces
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mimeType
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>maxSize
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
</table>



## Choice Restriction support

See [http://build.fhir.org/ig/HL7/sdc/behavior.html#choice-restriction](http://build.fhir.org/ig/HL7/sdc/behavior.html#choice-restriction)


<table>
  <tr>
   <td>Choice restriction
   </td>
   <td>Support
   </td>
   <td>Notes
   </td>
  </tr>
  <tr>
   <td>answerOption
   </td>
   <td>yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>answerValueSet
   </td>
   <td>WIP
   </td>
   <td>Working on contains and reference to ValueSet resource (add issues)
   </td>
  </tr>
  <tr>
   <td>answerExpression
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>required
   </td>
   <td>yes
   </td>
   <td>Core element in Questionnaire
   </td>
  </tr>
  <tr>
   <td>repeats
   </td>
   <td>yes
   </td>
   <td>Core element in Questionnaire
   </td>
  </tr>
  <tr>
   <td>readOnly
   </td>
   <td>WIP
   </td>
   <td>Core element in Questionnaire
   </td>
  </tr>
  <tr>
   <td>minOccurs
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>maxOccurs
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>optionExclusive
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>unitOption
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>unitValueSet
   </td>
   <td>No
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>referenceResource
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>referenceProfile
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>candidateExpression
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>lookupQuestionnaire
   </td>
   <td>no
   </td>
   <td>
   </td>
  </tr>
</table>



## Other extensions



* Hidden / WIP
* choice orientation (for itemLayout) / WIP
* entryFormat / No
* optionPrefix / No


# Extraction/Population

The SDC library provides support for data extraction (transforming questionnaire responses to FHIR resources, see [http://build.fhir.org/ig/HL7/sdc/extraction.html](http://build.fhir.org/ig/HL7/sdc/extraction.html)) and questionnaire population (transforming FHIR resources to questionnaire responses for prefilling questionnaires, see [http://build.fhir.org/ig/HL7/sdc/populate.html](http://build.fhir.org/ig/HL7/sdc/populate.html)).

There are three questionnaire population mechanisms: Observation-based population, Expression-based population, and StructureMap-based population. There are three corresponding data extraction mechanisms that are the reverse processes of the population mechanisms: Observation-based extraction, Definition-based extraction, and StructureMap-based extraction. The following table lists the corresponding population/extraction mechanisms on the same row and indicates the library's support.


<table>
  <tr>
   <td>Population mechanism
   </td>
   <td>Extraction mechanism
   </td>
   <td>Support
   </td>
  </tr>
  <tr>
   <td>Observation-based population
   </td>
   <td>Observation-based extraction
   </td>
   <td>no
   </td>
  </tr>
  <tr>
   <td>Expression-based population
   </td>
   <td>Definition-based extraction
   </td>
   <td>yes
   </td>
  </tr>
  <tr>
   <td>StructureMap-based population
   </td>
   <td>StructureMap-based extraction
   </td>
   <td>yes (StructureMap-based population population planned)
   </td>
  </tr>
</table>


To use population/extraction, see the `ResourceMapper` class in the `com.google.android.fhir.datacapture.mapping` package and the test cases.


# Other relevant features


<table>
  <tr>
   <td><strong>Feature/Extensions</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Prefill questionnaire
   </td>
   <td>Provide an optional questionnaire response to the library in order to pre-fill the questionnaire in the UI. This is normally used together with questionnaire population.
   </td>
  </tr>
  <tr>
   <td>Language extension support
   </td>
   <td>Provide translations for questionnaires
   </td>
  </tr>
  <tr>
   <td>Custom widgets
   </td>
   <td>Implement custom widgets for specific questionnaire items (e.g. bar code widget) that are not supported by the library, or to override the default widget provided by the library
   </td>
  </tr>
  <tr>
   <td>Validator API (WIP)
   </td>
   <td>Validate a QuestionnaireResponse conforms to the Questionnaire it is linked to
   </td>
  </tr>
</table>

