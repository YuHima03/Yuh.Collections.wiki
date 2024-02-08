# Yuh.Collections Wiki

> [!NOTE]
> 日本語版はページ後半にあります。

## Overview

This library provides collection types and some methods to search through a collection.

## Types

| Type name           | Summary                                                                                    |
| :------------------ | :----------------------------------------------------------------------------------------- |
| `ChunkedList<T>`    | Represents a list that holds elements in separated chunks to reduce the cost of resizing.  |
| `CircularBuffer<T>` | Represents a buffer that supports addition or removal at the front or back.                |
| `Deque<T>`          | Represents a basic double-ended queue.                                                     |
| `DequeSlim<T>`      | Represents a double-ended queue that often requires smaller memory-region than `Deque<T>`. |

## Static classes

| Class name               | Summary                                                                           |
| :----------------------- | :-------------------------------------------------------------------------------- |
| `CollectionsMarshal`     | Provides sets of methods to access the internal data structure of collections.    |
| `Searching.BinarySearch` | Provides methods that search for an element in a collection, using binary-search. |

---

## 概要

このライブラリは、コレクション型や、コレクション内を探索する関数群を提供しています。

## 型の一覧

| 型名                | 概要                                                                      |
| :------------------ | :------------------------------------------------------------------------ |
| `ChunkedList<T>`    | リサイズのコストを抑えるために, 要素をチャンクに分けて保持しているリスト. |
| `CircularBuffer<T>` | 先頭と末尾での要素の挿入・削除に対応したバッファ.                         |
| `Deque<T>`          | 一般的な両端キュー.                                                       |
| `DequeSlim<T>`      | `Deque<T>` よりも効率的にメモリ領域を扱う両端キュー.                      |

## 静的クラスの一覧

| クラス名                 | 概要                                                              |
| :----------------------- | :---------------------------------------------------------------- |
| `CollectionsMarshal`     | コレクション内部のデータ構造にアクセスするための方法を提供します. |
| `Searching.BinarySearch` | 二分探索を用いて, コレクション内を探索する関数群を提供します.     |
