## Overall Architecture

Should contain some description and links to components

Top level arch will be here

<in process of being edited>
Aggregator
* Description: SIPO
* Operation:
* Parameters:  word_width: number of bits in a word
*              memory_width: number of bits that are stored in one memory address
* Inputs:      input_pixels: word to be written to memory (word_width bits)
*              CLK: system clock
* Outputs:     aggregated_output: memory_width / word_width words in an array to be written to one memory address
*              valid: bit indicated when aggregated_output is valid
* Connections:
* Limitations:

Transpose Buffer
Description: PISO
Operation:
Parameters:
Inputs:    
Outputs:
Connections:  
Limitations:

Mapping Table
Description:
Operation:
Parameters:
Inputs:    
Outputs:
Connections:  
Limitations:

Address Generator
Description:
Operation:
Parameters:
Inputs:    
Outputs:
Connections:  
Limitations:

Memory Storage Wrapper
Description:
Operation:
Parameters:
Inputs:    
Outputs:
Connections:  
Limitations: