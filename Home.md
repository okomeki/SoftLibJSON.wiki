Welcome to the SoftLibJSON wiki!
ABNFから派生してできたJSONライブラリ。いろいろ便利。

概要

Javaから扱えるJSON ライブラリです。
Collection Flamework (List, Map)っぽい扱いが可能なので、Javaっぽく使えます。
ABNFを使っているのでParseが正確。
JSON-P、JSON-Bっぽい振る舞いもできます。(Java EE側にあわせています。Jakarta EE対応もできそうです)
JSON-Pと名前がかぶらないようクラス名のJSONは大文字です。

基本的な構成

package net.siisise.json;

* JSON 変換、雑用。
* JSONValue Object
* JSONBoolean boolean
* JSONNumber Number系 Integer, BigInteger など
* JSONString String
* JSONArray List, Set, Array
* JSONObject Map, Object

だいたいこんな関係です。


JSON-P, JSON-B