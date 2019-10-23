## Overall Architecture

Should contain some description and links to components

Top level arch will be here

### Aggregator  
Description: Groups input words together and outputs a group of words that are the SRAM width to store at an address in SRAM
Operation:  SIPO  
Parameters:  
* word_width - numbers of bits in a word  
* memory_width - numbers of bits that can be stored at an address in SRAM    
  
Inputs:  
* clk - system clock
* input_pixels - word bits  
  
Outputs:  
* aggregated_output - array of memory_width / word_width words to store at an address in SRAM  
  
Algorithms:  N/A  
Current Limitations:  
* memory_width should be divisible by word_width  
  
### Transpose Buffer  
Description: 
Operation:  
Parameters:
Inputs:
Outputs:
Algorithms:
Current Limitations:

### Reorder Buffer (Aggregator)  

### Reorder Buffer (Transpose Buffer)  