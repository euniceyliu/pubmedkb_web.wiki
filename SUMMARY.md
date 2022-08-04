## get_summary() 
```python
get_summary(kb,evidence_id_list,target=("type_name",("Disease", "MESH:D012871", "skin lesions"),"23644288"), query_filter="AP")
```


- **takes in** the following parameters:


|    Parameters    | Descriptions                                                                                                                                                                                                                                                                                                                                        |
|:----------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|        kb        | an api for running NEN and REL                                                                                                                                                                                                                                                                                                                      |
| evidence_id_list | a list of evidence ids                                                                                                                                                                                                                                                                                                                              |
|      target      |  demonstrates what the summary's content should be about. the overall structure of this parameter should be a tuple except only searching for a single PMID (in this case, the target will be a string). Futher examples are provided below.                                                                                                                                          |
|   query_filter   | specifices what kind of summary that the users are looking for and would correspond to the target. it is a string that can be **"AB"** (a pair with two entities), **"A"** (a single entity), **"P"** (PMID), **"AP"** (a signle entity + PMID) and **"ABP"** (a pair with two entities + PMID) |
                     
                     
- **target (searching for...)**
    - a single entity
        ```python
        - ("type_id_name", ("SNP","#RS:4925" ,"rs4925"))
        - ("type_name", ("SNP", "rs4925"))
        - ("type_id", ("SNP", "#RS:4925"))
        ```
    - a single pair with two entities
        ```python
        - target=("type_id_name",("Disease", "MESH:D012871", "skin lesions"),"type_id",("SNP", "#RS:4925"))
        ```
    - a PMID
        ```python
        - "22494505"
        ```
    - a singe entity + PMID
        ```python
        - ("type_name",("Disease", "MESH:D012871", "skin lesions"),"23644288")
        ```
    - a single pair with two entities + PMID
        ```python
        - ("type_name",("SNP", "RS#:4925", "rs4925"),"type_id",("Disease", "MESH:D012871", "skin lesions"),"29323258")
        ```

- **returns** *a tuple of strings* that have 2 different formats: 
    ```
    1. string summary
    ```
<img width="1115" height="200" alt="Screen Shot 2022-08-04 at 3 59 21 PM" src="https://user-images.githubusercontent.com/81632872/182795348-dee9f288-2e22-4feb-8633-8b6326f1d0e9.png">
    ```
    2. hypertext summary with corresponding coloring and emphasis
    ```
<img width="1310" height="200" alt="Screen Shot 2022-08-04 at 4 00 32 PM" src="https://user-images.githubusercontent.com/81632872/182795596-adc22524-0037-4f2c-a4ae-32ba72d55b34.png">

