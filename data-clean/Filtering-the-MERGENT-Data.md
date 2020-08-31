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
<!-- 2. Parses variables listed in [MERGENT variables converted to Boolean](MERGENT-variables-converted-to-Boolean) to boolean; -->
2. Saves filtered dataframe in `./data/MERGENT` dir.


## Dollar-Denominated Corporate MTNs filed under Rule 415:
FISD does not record covenant information for MTNs.

| N         | Y           | missing  | Total       | (\%)                 |
| --------: | ----------: | -------: | ----------: | -------------------: |
| 2,607     | 102,678     | 46       | 105,331     | 97.48                |

## Dollar-Denominated US Corporate Bonds with Missing Covenant Data
Data computed for MERGENT FISD sample of bonds maturing after December 2011. 

| Sample                                                           | Total        | Missing Covenant Data | \%          | Missing Subsequent Data | \%                    |
| ------:                                                          | -----------: | ------------------:   | ----------: | -----------:            | --------------------: |
| All (USD) US Corporate Bonds                                     | 138,833      | 117,182               | 84.41       | 28,084                  | 20.23                 |
| Excluding MTNs                                                   | 33,502       | 21,533                | 64.27       | 10,306                  | 30.76                 |
| Excluding MTNs and bonds w/ missing covenant AND subsequent data | 27,962       | 6,429                 | 22.99       | 4,766                   | 17.04                 |

## Other stats
- Number of bonds selected (including MTNs): 28080 out of 138833 (20.23%)
- Number of selected MTNs: 118 out of 105331 (0.11%)
- Number of convertible bonds among selected bonds: 2855 (10.17%)

