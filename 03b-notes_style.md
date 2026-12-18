{\rtf1\ansi\ansicpg1252\cocoartf2909
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # \{\{ zt.title \}\}\
<small>\{% for author in zt.authors limit:1 %\}\{\{ author.fullName | split: " " | last \}\}\{% endfor %\}\{% if zt.authors.size > 1 %\} et al.\{% endif %\}, \{\{ zt.date | date: "%Y" \}\}</small>\
\
> [!Synth]\
> **Contribution**:: \
> **Take-over**:: \
> **Tags**:: \{\{ zt.tags | map: "name" | join: ", " \}\}\
\
> [!Abstract]\
> \{\{ zt.abstract | replace: "\
", " " \}\}\
\
\{% assign tagnames = zt.tags | map: "name" %\}\
\{% if tagnames contains "stats" %\}\
> [!Method]\
> **Model / approach**:: \
> **Key assumptions**:: \
> **Compared against**:: \
> **Software**:: \
\
## Key formulas\
$$\
\
$$\
*Notation*: \
\
\{% endif %\}\
# Personal Notes\
\
\
# Annotations\
\{% for annotation in zt.annotations %\}\
\{% render_annotation annotation %\}\
\{% endfor %\}\
\
---\
\
> [!md]- Publication info\
> **Citation**:: \{\{ zt.authors | map: "fullName" | join: "; " \}\} (\{\{ zt.date | date: "%Y" \}\}). \{\{ zt.title \}\}. *\{\{ zt.containerTitle \}\}*.\
> **Authors**:: \{\{ zt.authors | map: "fullName" | join: "; " \}\}\
> **Year**:: \{\{ zt.date | date: "%Y" \}\}}