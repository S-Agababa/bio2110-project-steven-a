Steven A

# Analysis of HIV Pol Amino Acid Sequence

## How has HIV Pol Site Variability Changed between the 1980s and 2020s?

### Description
This project analyzes the variability of amino acid in the HIV pol polyprotein sequence using from the Los Alamos HIV Database for 1980 to 1984 and contemporary samples from 2020-2023. The regions within the sequence including the protease, reverse transcriptase, and integrase sequences are compared to see the relative variability between regions of the sequence. Gap aligned sequences created with MEGA's MUSCLE algorithm are read into the notebook with Biopython's AlignIO submodule and then DataFrames for each time period are constructed to summarize amino acid coverage and variability.

- 1980s samples n = 78
- 2020s samples n = 1121

Data Source: https://www.hiv.lanl.gov/
### How to run notebook
Open notebooks/BIO2110_HIV_Pol_Sequence_Analysis.ipynb in Google Colab and run all cells or download and run in Jupyter Notebook application

### Python Libraries Needed
- Biopython
- Pandas
- NumPy
- Matplotlib
- Google Colab

### AI Use
AI used in the development three functions used in program as specified in notebook.
