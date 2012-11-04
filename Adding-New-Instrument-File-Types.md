### Creating a Parser

Superusers can easily add new instruments via the administration interface in ACData. However, adding new instrument file types will require developing new parser classes. These live in the `lib` folder.

The parser classes can extend KeyValuePairFileParser like the following:
* CPParseStrategy
* FsmFileParser
* NmrFolderParser
* PotentiostatFileParser
* SpFileParser

The above parsers use the lists `CORE_TAGS`, `EXTENDED_TAGS`, `SUPPLIED_TAGS` and `TAG_MAPPINGS` to generate the different types of metadata. Given a instrument's file output:
* `CORE_TAGS` is the list of tags to be displayed as primary metadata for the dataset. 
* `EXTENDED_TAGS` is the list of tags to be displayed as secondary metadata for the dataset. 
* `SUPPLIED_TAGS` is the list of tags not present in the file that should be prompted for in ACData when creating a dataset.
* `TAG_MAPPINGS` is a hash which maps the specified tags into a human readable form. For example, in the NMR parser, `'##$TI' => "Sample Name"`. Core or extended tags without tag mappings will be imported into ACData as it is in the uploaded file.

Some of the instrument files uploaded to ACData may share the same extension but have a different instrument file type, such as a Potentiostat .txt file and a Capillary Porometer .txt file. To ensure the metadata is extracted correctly, each parser has a method `recognise?` to find a unique element of the file to identify what type of instrument file it is.

Another method that is `do_file_specific_parsing`, which is used for non trivial metadata extraction. i.e The metadata is not simply a tag and a value on the same line.

As in the NmrFolderParser class, you can also override the `parse` method to traverse the uploaded folder structure to read a specific file.

Below shows some examples of instrument file type descriptions. The `parser_name` is the class name of the parser, `filter` is the list of extensions delimited by ';' and `visualisation_handler` is used to display the visualisation on the dataset page.

In `config/instrument_file_types.yml`:
<pre>
    - 
      name: JCAMP-DX (v4)
      filter: dx; jdx
      parser_name: JDX4FileParser
      visualisation_handler: JCAMPDXVisualisation
    -
      name: JCAMP-DX (v5)
      filter: dx; jdx
      parser_name: JDX5FileParser
      visualisation_handler: JCAMPDXVisualisation
</pre>
There are different versions of JCAMP-DX files and by specifying the class of the file parser, ACData will be able to detect which version the uploaded file is. It will only try to parse files with the extension `.dx` and `.jdx`.

<pre>
    -
      name: SP (RamanStation)
      filter: sp; spa; spc; spg
      parser_name: SpFileParser
</pre>
Note that the above does not have a `visualisation_handler`, so it will not be a candidate for displaying a visualisation on the dataset page.

<pre>
    -
      name: Potentiostat (.txt)
      filter: txt
      parser_name: PotentiostatFileParser
      visualisation_handler: PotentiostatVisualisation
    -
      name: Potentiostat (.ifi)
      filter: ifi
</pre>
The Potentiostat instrument has unique files such as the `.ifi`, which do have have metadata extracted to ACData, but can still be associated with the instrument so that duplicates are not uploaded.

### Adding File Types to ACData
The `config/instrument_file_types.yml` file is only used at the initial seed process. So if new instrument file types are to be included, you should define your file types in there and its respective instrument in the `config/instruments.yml` file.

However, to add a new file type to an already deployed server, you have to create a new InstrumentFileType record in the database manually. If parsing is required, the parser file will need to be copied to the `lib` folder.

Restart the server. After restarting, the new instrument can be added and associated with the new file type through the administrative interface.