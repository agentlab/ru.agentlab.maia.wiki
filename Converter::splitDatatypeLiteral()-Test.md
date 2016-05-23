Test method `Converter::splitDatatypeLiteral()` which split literal into 3 parts:
* Literal value;
* Literal language;
* Literal datatype;

### Test cases:

<table border="thin single black collapse">                                                                                                                        
	<thead>                                                                                                                                                           
		<tr><th rowspan="2">##  <th>Input     			<th colspan="3">Output										<th rowspan="2">Comment                           
		<tr>					<th>Parameter 			<th>Literal 		<th>Language<th>Datatype                                                                  
	<thead>                                                                                                                                                           
	<tbody>                                                                                                                                                           
		<tr><td> 0 <td>"" 								<td>""				<td>null 	<td>null					<td>test empty string                             
		<tr><td> 1 <td>"^^rdf:XMLLiteral" 				<td>""				<td>null 	<td>"rdf:XMLLiteral"		<td>test only datatype                            
		<tr><td> 2 <td>"^^&lt;RDF#XMLLiteral&gt;" 		<td>""				<td>null 	<td>"&lt;RDF#XMLLiteral&gt;"<td>test only full datatype                       
		<tr><td> 3 <td>"@ru" 							<td>""				<td>"ru" 	<td>null					<td>test only language                            
		<tr><td> 4 <td>"@ru-RU" 						<td>""				<td>"ru-RU" <td>null					<td>test only language                            
		<tr><td> 5 <td>"@en^^rdf:XMLLiteral" 			<td>""				<td>"en" 	<td>"rdf:XMLLiteral"		<td>test language and datatype                    
		<tr><td> 6 <td>"@en^^&lt;RDFS#Literal&gt;" 		<td>""				<td>"en" 	<td>"&lt;RDFS#Literal&gt;"	<td>test language and full datatype               
		<tr><td colspan="6">                                                                                                                                          
		<tr><td> 7 <td>"some" 							<td>"some"			<td>null 	<td>null					<td>test single word string                       
		<tr><td> 8 <td>"test^^rdf:XMLLiteral" 			<td>"test"			<td>null 	<td>"rdf:XMLLiteral"		<td>test single word and datatype                 
		<tr><td> 9 <td>"test^^&lt;RDF#XMLLiteral&gt;"	<td>"test"			<td>null 	<td>"&lt;RDF#XMLLiteral>"	<td>test single word and full datatype            
		<tr><td>10 <td>"тест@ru" 						<td>"тест"			<td>"ru" 	<td>null					<td>test single word and language                 
		<tr><td>11 <td>"тест@ru-RU" 					<td>"тест"			<td>"ru-RU" <td>null					<td>test single word and language                 
		<tr><td>12 <td>"test@en^^rdf:XMLLiteral" 		<td>"test"			<td>"en" 	<td>"rdf:XMLLiteral"		<td>test single word language and datatype        
		<tr><td>13 <td>"test@en^^&lt;RDF#XMLLiteral&gt;"<td>"test"			<td>"en" 	<td>"&lt;RDF#XMLLiteral&gt;"<td>test single word language and full datatype   
		<tr><td colspan="6">                                                                                                                                          
		<tr><td>14 <td>"some more" 						<td>"some more"		<td>null 	<td>null					<td>test multiple words string                    
		<tr><td>15 <td>"test w 2^^rdf:XMLLiteral" 		<td>"test w 2"		<td>null 	<td>"rdf:XMLLiteral"		<td>test multiple words and datatype              
		<tr><td>16 <td>"test^^&lt;OWL#XMLLiteral&gt;" 	<td>"test"			<td>null 	<td>"&lt;OWL#XMLLiteral&gt;"<td>test multiple words and full datatype         
		<tr><td>17 <td>"тест 2 3@ru" 					<td>"тест 2 3"		<td>"ru" 	<td>null					<td>test multiple words and language              
		<tr><td>18 <td>"тест qwe@ru-RU" 				<td>"тест qwe"		<td>"ru-RU" <td>null					<td>test multiple words and language              
		<tr><td>19 <td>"test@en^^rdf:XMLLiteral" 		<td>"test"			<td>"en" 	<td>"rdf:XMLLiteral"		<td>test multiple words language and datatype     
		<tr><td>20 <td>"test@en^^&lt;XSD#XMLLiteral&gt;"<td>"test"			<td>"en" 	<td>"&lt;XSD#XMLLiteral&gt;"<td>test multiple words language and full datatype
		<tr><td colspan="6">                                                                                                                                          
		<tr><td>21 <td>"som\r\n\tmore" 					<td>"som\r\n\tmore"	<td>null 	<td>null					<td>test \r\n\t in literal                        
		<tr><td>22 <td>"2^2^^owl:real" 					<td>"2^2"			<td>null 	<td>"owl:real"				<td>test ^ in literal                             
		<tr><td>23 <td>"2^^2^^owl:real" 				<td>"2^^2"			<td>null 	<td>"owl:real"				<td>test ^^ in literal                            
		<tr><td>24 <td>"2^^2@^^owl:real" 				<td>"2^^2"			<td>"" 		<td>"owl:real"				<td>test ^^ and @ in literal                      
		<tr><td>25 <td>"email@dot.com@en^^xsd:real" 	<td>"email@dot.com"	<td>"en" 	<td>"xsd:real"				<td>test @ in literal                             
	</tbody>                                                                                                                                                          
</table>                                                                                                                                                           


Used Namespaces:
* RDF = http://www.w3.org/1999/02/22-rdf-syntax-ns#
* RDFS = http://www.w3.org/2000/01/rdf-schema#
* OWL = http://www.w3.org/2002/07/owl#
* XSD = http://www.w3.org/2001/XMLSchema#