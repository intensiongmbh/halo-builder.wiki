# HALO - Hypertext standard for UI generation

This document describes a media type that defines data and its references and is designed to provide a multilingual interface for managing this data.

## 1. Requirements

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [[RFC2119](https://tools.ietf.org/html/rfc2119)].

## 2. Multilingualism

A simple JSON object is used to display data in different languages. This object consists of several key-value pairs and MUST contain at least one entry.

### key

In the first version, the language key is defined as a two-character alpha-2 code according to [[ISO 639-1:2002](https://www.iso.org/standard/22109.html)].