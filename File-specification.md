A matrix file, containing one or more matrices, is specified by a sequence of <em>key=value</em> pairs, 
separated by semicolons. 

Common keys that are always required: 

<table style="width:24cm"; border="1">
 <col style="width:25%">
 <col style="width:30%">
 <col style="width:45%">
 <thead>
  <tr>
    <td><b>Key</b></td>
    <td><b>Description</b></td>
    <td><b>Valid values</b></td>
   </tr>
 </thead>
 <tbody>
   <tr>
    <td>file</td>
    <td>Path to the file containing the matrices</td>
    <td>Existing file path</td>
   <tr>
    <td>format</td>
    <td>Format of the file containing the matrices</td>
    <td>txt (Text format) <br> 
        mtp (Minutp format) <br> 
        visum (PTV Visum binary format) <br>
        omx (Open Matrix Format) <br> 
        4g (4g Format)
    </td>
 </tbody>
</table> 

Additional input file keys (depending on the format):

<table style="width:24cm"; border="1">
 <col style="width:10%">
 <col style="width:15%">
 <col style="width:30%">
 <col style="width:35%">
 <col style="width:10%">
 <thead>
  <tr>
    <td><b>Format</b></td>
    <td><b>Key</b></td>
    <td><b>Description</b></td>
    <td><b>Valid values</b></td>
    <td><b>Default</b></td>
   </tr>
 </thead>
 <tbody>
   <tr>
    <td rowspan="5">txt</td>
    <td>encoding</td>
    <td>Text encoding</td>
    <td>Valid encoding name</td>
    <td>ascii</td>
   </tr>
   <tr>
    <td>delim</td>
    <td>Column delimiter</td>
    <td>comma <br> tab <br> semicolon <br> space</td>
    <td>tab</td>
   </tr>
   <tr>
    <td>separator</td>
    <td>Decimal separator</td>
    <td>comma <br> point</td>
    <td>point</td>
   </tr>
   <tr>
    <td>e3separator</td>
    <td>Thousand separator</td>
    <td>comma <br> point <br> none</td>
    <td>none</td>
   </tr>
   <tr>
    <td>header</td>
    <td>File contains header line</td>
    <td>false <br> true</td>
    <td>true</td>
   </tr>
   <tr>
    <td>mtp</td>
    <td>prec</td>
    <td>Multiplier applied to the matrices</td>
    <td>Integer value <em>n</em> to indicate a multiplier value <em>10<sup>n</sup></em></td>
    <td>0</td>
   </tr>
  </tbody>
</table> 

Additional output file keys (depending on the format):

<table style="width:24cm"; border="1">
 <col style="width:10%">
 <col style="width:15%">
 <col style="width:30%">
 <col style="width:35%">
 <col style="width:10%">
 <thead>
  <tr>
    <td><b>Format</b></td>
    <td><b>Key</b></td>
    <td><b>Description</b></td>
    <td><b>Valid values</b></td>
    <td><b>Default</b></td>
   </tr>
 </thead>
 <tbody>
   <tr>
    <td rowspan="7">txt</td>
    <td>encoding</td>
    <td>Text encoding</td>
    <td>Valid encoding name</td>
    <td>ascii</td>
   </tr>
   <tr>
    <td>delim</td>
    <td>Column delimiter</td>
    <td>comma <br> tab <br> semicolon <br> space</td>
    <td>tab</td>
   </tr>
   <tr>
    <td>separator</td>
    <td>Decimal separator</td>
    <td>comma <br> point</td>
    <td>point</td>
   </tr>
   <tr>
    <td>e3separator</td>
    <td>Thousand separator</td>
    <td>comma <br> point <br> none</td>
    <td>none</td>
   </tr>
   <tr>
    <td>header</td>
    <td>Write header line to file</td>
    <td>false <br> true</td>
    <td>true</td>
   </tr>
   <tr>
    <td>decimals</td>
    <td>Number of decimals written to file</td>
    <td>Integer value</td>
    <td>3</td>
   </tr>
   <tr>
    <td>bom</td>
    <td>Write byte order mark to file</td>
    <td>false <br> true</td>
    <td>false</td>
   </tr>
   <tr>
    <td>mtp</td>
    <td>prec</td>
    <td>Multiplier to be applied to the matrices</td>
    <td>Integer value <em>n</em> to indicate a multiplier value <em>10<sup>n</sup></em></td>
    <td>0</td>
   </tr>
   <tr>
    <td>omx</td>
    <td>prec</td>
    <td>Storage precision</td>
    <td>float32 <br> float64</td>
    <td>float32</td>
   </tr>
   <tr>
    <td rowspan="2">4g</td>
    <td>prec</td>
    <td>Storage precision</td>
    <td>float16 <br> float32 <br> float64</td>
    <td>float32</td>
   </tr>
   <tr>
    <td>compress</td>
    <td>Compression method</td>
    <td>none <br> gzip</td>
    <td>gzip</td>
   </tr>
  </tbody>
</table>
