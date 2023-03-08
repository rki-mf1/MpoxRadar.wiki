# Overview

Advanced Tool - Advanced User


# Getting started

### 1. Select the Advanced tool 

|<kbd><img  src="https://user-images.githubusercontent.com/8342780/223686454-e4a661fa-0fd6-4a01-8c49-f66617de6117.png" width="800" height="300"></kbd>|
|-|

### 2. MpoxSonar bar

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223691224-913de151-3d53-44e5-ada6-20317e79391d.png" width="800" height="300"></kbd>|
|-|

* A.

* B.

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223694535-384e8699-52ae-4bfb-928b-ea76896ffb3b.png" width="300" height="200"></kbd>|
|-|

* C.

-------

**Note: **

|<kbd><img  src="https://user-images.githubusercontent.com/8342780/223692418-bf9f31e5-a38a-4b90-88c2-35a003a35ec1.png" width="700" height="300"></kbd>|
|-|


### 3. Once after clicking

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223695807-1971e8b3-3064-4a97-a722-8abd64d9441e.png" width="500" height="200"></kbd>|
|-|


### 4. Table Output

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223696193-a9959403-45d3-4eb7-8341-39cd2e86e60d.png" width="800" height="500"></kbd>|
|-|


### 5. Map Output


|<kbd><img src="https://user-images.githubusercontent.com/8342780/223696280-75ee03db-6543-4962-b35a-e211d0dddbc8.png" width="800" height="500"></kbd>|
|-|

## Example Use cases

<table class="relative table table-bordered" style="width: 100%; margin-top: 10px;">
<thead>
<tr><th>Description</th><th>Example command</th></tr>
</thead>

<tbody>
<tr><td>Select all samples from reference 'NC_063383.1', and in USA</td><td>match -r NC_063383.1 --COUNTRY USA</td></tr>
<tr><td>Select all samples that have a range from 1 to 60 of deletion mutation (e.g., del:1-60, del:1-6, del:11-20).</td><td>match --profile del:1-60</td></tr>
<tr><td>Select all samples except samples contain C162331T mutation (‘^’ = exclude/neglect)</td><td>match --profile ^C162331T</td></tr>
<tr><td><div>Combine with 'OR' search; for example, get all samples that have mutation at L246F in all references.</div><div>In our case;</div><li><span style="color: blue;">OPG188</span>: <strong>L246F</strong> for NC_063383</li><li><span style="color: blue;">MPXV-UK_P2-164</span>: <strong>L246F</strong> for MT903344.1</li><li><span style="color: blue;">MPXV-USA_2022_MA001-164</span>: <strong>L246F</strong> for ON563414.3</li><div>(provide --profile tag separately)</div></td><td><div>match --profile OPG188:L246F --profile</div><div>MPXV-UK_P2-164:L246F --profile</div><div>MPXV-USA_2022_MA001-164:L246F</div></td></tr>
<tr><td><strong>'AND'</strong> operation; for example, get all samples that have a mutation at <strong>A151461C and exact 1-6 deletion</strong>(concate a query at same --profile)</td><td>match --profile A151461C del:=1-=6</td></tr>
<tr><td>Select all samples from sequence length in a range between 197120 and 197200 base pairs</td><td>match --LENGTH &gt;197120 &lt;197200</td></tr><tr><td>Get sample by name.</td><td>match --sample ON585033.1</td></tr>
</tbody>

</table>