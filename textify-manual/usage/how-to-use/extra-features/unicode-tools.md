---
description: How can I manage Unicode characters?
icon: square-u
---

# Unicode Tools

Unicode tools are extra features of Textify that allow you to manage the Unicode characters and get information about them.

***

## <mark style="color:$primary;">Analysis tools</mark>

You can use the `UnicodeQuery` class found in the `Textify.Data.Unicode` namespace.

<details>

<summary>Available functions</summary>

The UnicodeQuery class contains the following functions:

<table><thead><tr><th width="309.6666259765625">Function</th><th>Description</th></tr></thead><tbody><tr><td><code>QueryChar(char)</code></td><td>Queries a Unicode character and gets its information with a char.</td></tr><tr><td><code>QueryChar(int)</code></td><td>Queries a Unicode character and gets its information with a char number.</td></tr><tr><td><code>QueryChar(char, UnicodeQueryType)</code></td><td>Queries a Unicode character and gets its information with a char and a query type.</td></tr><tr><td><code>QueryChar(int, UnicodeQueryType)</code></td><td>Queries a Unicode character and gets its information with a char number and a query type.</td></tr></tbody></table>

</details>

<details>

<summary>Available query types</summary>

You can control which Unicode database this feature uses using the `UnicodeQueryType` enumeration:

* `Simple`: Simple Unicode characters without the Unihan characters and their info
* `Unihan`: All Unihan Unicode characters with just the Unihan info
* `Full`: All characters with their Unihan info

</details>

***

## <mark style="color:$primary;">Other tools</mark>

You can use the `UnicodeTools` class found in the `Textify.Data.Unicode` namespace to get access to other tools.

<details>

<summary>Reverse RTL</summary>

The following functions are available:

| Function       | Description                  |
| -------------- | ---------------------------- |
| `ReverseRtl()` | Reverses the RTL characters. |

{% hint style="info" %}
This function is available when `libicu` is installed. You may have to specify the path to the `libicu` and the `libicudata` libraries in some cases with `IcuLibPath` and `IcuDataLibPath`.
{% endhint %}

</details>

***

## <mark style="color:$primary;">Unicode chunk format</mark>

Textify uses a binary file that consists of compressed chunks of Unicode UCD XML files to ensure that lookups are always fast and that memory footprint is low.

<details>

<summary>Specification</summary>

A single Textify Unicode Chunkset (TXUC) binary file, which can be found [here](https://github.com/Aptivi-Analytics/UnicodeList), contains a group of compressed chunks, which reduces the total Unicode UCD XML file size from 223 MB to 15.1 MB. This reduces both the processing and the transfer overhead while allowing quick lookups.

The Unicode binary file has the below structure:

```
+-----------------------------------------------------------------+
|TXUC|v|chcn|         chunk1        |         chunk2        | ... |
                        |                       |
            |fiCp| offset |cLen|rLen|fiCp| offset |cLen|rLen|
+-----------------------------------------------------------------+

[4]  uint32  magic ("TXUC")
[1]  byte    version
[4]  int32   chunkCount
[20] chunkCount x
     {
     [4] int32 firstCp
     [8] int64 offset
     [4] int32 compressedLength
     [4] int32 rawLength
     }
```

The magic number and the version number, which is always 1, denote whether it's a valid TXUC binary file or not. After that, the count of chunks determines how many compressed chunks the file contains, along with the following information:

<table><thead><tr><th width="170">Variable</th><th>Description</th></tr></thead><tbody><tr><td><code>firstCp</code></td><td>The first Unicode character number in the compressed chunk</td></tr><tr><td><code>offset</code></td><td>Offset of which describes the first byte of a compressed chunk</td></tr><tr><td><code>compressedLength</code></td><td>Length of the compressed chunk</td></tr><tr><td><code>rawLength</code></td><td>Length of the chunk after decompression</td></tr></tbody></table>

After an array of chunks, the file stores a group of compressed chunk data corresponding to each Unicode character. By default, the number of Unicode characters per chunk is 32.

Textify uses those variables to get the appropriate compressed chunk, and attempts to decompress it. After decompression is complete, Textify uses the following variables:

```
+-----------------------------------------------+
|len |  cps[count]  | offsets[count+1]  | [...] |
            |                 |
     |cp1 |cp2 |... |off1|off2|off3|... |
+-----------------------------------------------+

[4] int32   count
[4] int32   cps[count]            (strictly ascending)
[4] int32   offsets[count + 1]    (relative to payload start; last = payload length)
```

The above variables are described as follows:

<table><thead><tr><th width="167.33331298828125">Variable</th><th>Description</th></tr></thead><tbody><tr><td><code>count</code></td><td>The amount of Unicode codepages in the chunk</td></tr><tr><td><code>cps[count]</code></td><td>The array of Unicode codepage numbers</td></tr><tr><td><code>offsets[count+1]</code></td><td>Group of offset numbers in the chunk for a codepage</td></tr></tbody></table>

After an array of offsets, the entry contents follow, which Textify uses to parse the XML fragment to get information about the character.

</details>
