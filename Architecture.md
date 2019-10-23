## Overall Architecture

Should contain some description and links to components

Top level arch will be here

### Aggregator  
Description: Groups input words together and outputs a group of words that are the SRAM width to store at an address in SRAM
Operation:  SIPO  
Parameters:  
* clk - system clock
* word_width - numbers of bits in a word  
* memory_width - numbers of bits that can be stored at an address in SRAM    

Inputs:  
* input_pixels - word bits  

Outputs:  
* aggregated_output - array of memory_width / word_width words to store at an address in SRAM  

Algorithms:  N/A  
Current Limitations:  
* memory_width should be divisible by word_width  

### Transpose Buffer  
Description: Organizes rows of pixels stored in addresses of SRAM into columns that can be output to registers in the interconnect.
Operation:  PISO, using a double buffer to simultaneously store words from SRAM while outputting columns to interconnect shift registers    
Parameters:  
* clk - system clock
* reset - system reset
* word_width - numbers of bits in a word  
* memory_width - numbers of bits that can be stored at an address in SRAM    
* interconnect_out   

Inputs:  
* sram_input - data read from an address in SRAM
* valid_input - vector as long as sram_input indicating which words in sram_input need to be stored currently in the transpose buffer  

Outputs:  
* valid_col_pixels - column of pixels to interconnect shift registers  
* read_valid - output data is valid  
* stencil_valid - entire stencil is valid  

Algorithms: N/A  
Current Limitations:  

### Reorder Buffer (Aggregator)  

### Reorder Buffer (Transpose Buffer)  