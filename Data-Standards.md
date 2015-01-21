# Introduction 

This document describes standard formats for tracks and modules that can be uploaded by users or are included by default in GGBweb.

# Data Tracks

## Server-side

GGBweb provides a small collection of verified track data. These data are located in server-side MongoDB collections with the following structure:

    **GGBweb_collection** 
    {
    _id: <ObjectID>,
    name: text,
    desc: text,
    start: int,
    stop: int,
    strand: text,
    chr: text,
    value: decimal,
    link: optional <ObjectID>
    }

If the data represents a single genomic position, the `start` and `stop`

## Client-side

GGBweb also provides services for users to upload their own custom data tracks. These data can be specified in a tab delimited text with the following format:

    # AbgR
    start    stop    strand    chr    value

# Modules

## Server-side

## Client-side
