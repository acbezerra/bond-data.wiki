## Merging the Bond Issue and Ratings datasets from MERGENT FISD
1. Loads the MERGENT Bond Issue dataset in `./data/MERGENT` dir.;
    - Removes non-perpetual bonds with missing maturity date;
    - Removes bonds with maturity prior to 2011-12-31.
2. Loads the MERGENT Ratings dataset in `./data/MERGENT` dir.;
    - Optionally, keeps only the entries with a rating from Moody's or S&P; (default: yes)
3. Merges the Ratings and Bond Issue dataframes by matching entries on the "BOND_ID" variable;
    - Optionally, computes the rate of success. (default: yes)
4. Optionally compares stats of the pre- and post-filter MERGENT datasets; (default: yes)
    - \# observations (rows) before and after filtering ratings;
    - \# unique CUSIPs before and after filtering ratings;
    - \% observations with missing rating type data.

## Filtering the DataFrame
1. Drops columns not used in the analysis;
2. Parses variables listed in [MERGENT variables converted to Boolean](MERGENT-variables-converted-to-Boolean) to boolean;
3. Saves filtered dataframe in `./data/MERGENT` dir.