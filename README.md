# Custolog custody law MCP server

Child custody law for AI assistants: US states and Canadian provinces in plain English, with the statute, the official source and the date each fact was checked, plus custody schedule math (2-2-3, 2-2-5-5, alternating weeks and more) and a custody glossary. More countries are added as the site covers them.

The server is hosted. Connect your client to:

```
https://custolog.com/mcp
```

It speaks Streamable HTTP and needs no API key or sign-in. All five tools are read-only. This repository holds the documentation, the directory metadata and a small stdio bridge for clients that only start local servers. Every answer comes from custolog.com; the repository holds no legal data.

Documentation and REST endpoints for the same data: https://custolog.com/developers/

General information, not legal advice. Laws change; check the statute and talk to a lawyer licensed where you live.

## Connect a client

### Claude Code

```
claude mcp add --transport http custolog https://custolog.com/mcp
```

Or in `.mcp.json` at the project root:

```json
{
  "mcpServers": {
    "custolog": { "type": "http", "url": "https://custolog.com/mcp" }
  }
}
```

### Claude Desktop and claude.ai

Customize > Connectors > + Add > Add custom connector. Name: `Custolog`, URL: `https://custolog.com/mcp`, Authentication: No sign in.

### Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "custolog": { "url": "https://custolog.com/mcp" }
  }
}
```

### VS Code

`.mcp.json` at the workspace root:

```json
{
  "mcpServers": {
    "custolog": { "type": "http", "url": "https://custolog.com/mcp" }
  }
}
```

### Clients that only run local (stdio) servers

```
git clone https://github.com/zeisoft/custolog-mcp
cd custolog-mcp
pnpm install && pnpm run build
```

Then point the client at `node /path/to/custolog-mcp/dist/index.js`. The bridge reads JSON-RPC messages from stdin, posts each one to `https://custolog.com/mcp` and writes the answer to stdout. Node 18 or later. The `Dockerfile` runs the same bridge.

## Tools

The schemas below are copied from the server's `tools/list` answer.

### `list_jurisdictions`: List custody law jurisdictions

List the countries and regions (United States: state; Canada: province) that have custody law summaries, with each one's code, name, one-line description, the day its facts were last checked and its custolog.com page. Use it first to learn the valid country and region codes for get_custody_law. Child custody laws for 2 countries: United States (51 states) and Canada (9 provinces), with statutes and sources, plus custody schedule math. Examples: {}, {"country": "us"}.

| Argument | Type | Required | Description |
|---|---|---|---|
| `country` | string (`us`, `ca`) | no | Optional: list one country only. Country code from list_jurisdictions. |

<details><summary>Input and output schema</summary>

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "country": {
        "type": "string",
        "enum": [
          "us",
          "ca"
        ],
        "description": "Optional: list one country only. Country code from list_jurisdictions.",
        "examples": [
          "us",
          "ca"
        ]
      }
    },
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "apiVersion": {
        "type": "string"
      },
      "coverage": {
        "type": "string"
      },
      "countries": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "code": {
              "type": "string"
            },
            "name": {
              "type": "string"
            },
            "regionTerm": {
              "type": [
                "string",
                "null"
              ],
              "description": "What the country calls its regions (state, province, jurisdiction); null when it has none."
            },
            "regionTermPlural": {
              "type": [
                "string",
                "null"
              ]
            },
            "url": {
              "type": "string",
              "format": "uri"
            },
            "apiUrl": {
              "type": "string",
              "format": "uri"
            },
            "regions": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "code": {
                    "type": "string"
                  },
                  "name": {
                    "type": "string"
                  },
                  "hubLine": {
                    "type": "string"
                  },
                  "checked": {
                    "type": [
                      "string",
                      "null"
                    ]
                  },
                  "updated": {
                    "type": [
                      "string",
                      "null"
                    ]
                  },
                  "url": {
                    "type": "string",
                    "format": "uri"
                  },
                  "apiUrl": {
                    "type": "string",
                    "format": "uri"
                  },
                  "guides": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "code": {
                          "type": "string"
                        },
                        "name": {
                          "type": "string"
                        },
                        "url": {
                          "type": "string",
                          "format": "uri"
                        },
                        "apiUrl": {
                          "type": "string",
                          "format": "uri"
                        }
                      },
                      "required": [
                        "code",
                        "name",
                        "url",
                        "apiUrl"
                      ]
                    },
                    "description": "Sub-guides of this region (not regions themselves); pass a guide code as region to get_custody_law."
                  }
                },
                "required": [
                  "code",
                  "name",
                  "hubLine",
                  "checked",
                  "updated",
                  "url",
                  "apiUrl"
                ]
              }
            }
          },
          "required": [
            "code",
            "name",
            "regionTerm",
            "regionTermPlural",
            "url",
            "apiUrl",
            "regions"
          ]
        }
      },
      "url": {
        "type": "string",
        "format": "uri",
        "description": "The custolog.com page this answer comes from. Link to it when you show the answer."
      },
      "attribution": {
        "type": "object",
        "description": "Required credit: link to the custolog.com page in \"url\" when you show the answer.",
        "properties": {
          "required": {
            "type": "boolean"
          },
          "text": {
            "type": "string"
          },
          "url": {
            "type": "string",
            "format": "uri"
          },
          "html": {
            "type": "string"
          }
        },
        "required": [
          "required",
          "text",
          "url",
          "html"
        ]
      },
      "disclaimer": {
        "type": "string",
        "description": "General information, not legal advice. Show it with the answer."
      }
    },
    "required": [
      "apiVersion",
      "coverage",
      "countries",
      "url",
      "attribution",
      "disclaimer"
    ]
  }
}
```

</details>

### `get_custody_law`: Get custody law for a country or region

Get the custody law summary for one country, or for one region of it: a plain-English summary, key facts with the statute or source and the day each was checked, the key statute sections with links to their official text, FAQ answers, sources and the statute set it was checked against. Without region it returns the country's national layer (and the list of its regions). Sub-guides (for example a state's standard possession order) are returned as guides on their parent region and can be requested by their own code. The law differs by place; every answer links to its custolog.com page. Examples: {"country": "us"}, {"country": "us", "region": "alabama"}.

| Argument | Type | Required | Description |
|---|---|---|---|
| `country` | string (`us`, `ca`) | yes | The country. Country code from list_jurisdictions. |
| `region` | string | no | Optional region or sub-guide code from list_jurisdictions (lowercase slug). Leave out for the national layer. Not valid for a country without regions. |

<details><summary>Input and output schema</summary>

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "country": {
        "type": "string",
        "enum": [
          "us",
          "ca"
        ],
        "description": "The country. Country code from list_jurisdictions.",
        "examples": [
          "us",
          "ca"
        ]
      },
      "region": {
        "type": "string",
        "pattern": "^[a-z0-9-]{2,48}$",
        "description": "Optional region or sub-guide code from list_jurisdictions (lowercase slug). Leave out for the national layer. Not valid for a country without regions.",
        "examples": [
          "alabama"
        ]
      }
    },
    "required": [
      "country"
    ],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "apiVersion": {
        "type": "string"
      },
      "level": {
        "type": "string",
        "enum": [
          "national",
          "region",
          "guide"
        ]
      },
      "country": {
        "type": "object",
        "properties": {
          "code": {
            "type": "string"
          },
          "name": {
            "type": "string"
          },
          "regionTerm": {
            "type": [
              "string",
              "null"
            ]
          },
          "regionTermPlural": {
            "type": [
              "string",
              "null"
            ]
          }
        },
        "required": [
          "code",
          "name"
        ]
      },
      "region": {
        "type": "object",
        "properties": {
          "code": {
            "type": "string"
          },
          "name": {
            "type": "string"
          }
        },
        "required": [
          "code",
          "name"
        ]
      },
      "parent": {
        "type": [
          "string",
          "null"
        ],
        "description": "For a guide: the code of the region it belongs to."
      },
      "title": {
        "type": "string"
      },
      "summary": {
        "type": "string"
      },
      "checkedAgainst": {
        "type": "string",
        "description": "The statute set the page was checked against."
      },
      "updated": {
        "type": [
          "string",
          "null"
        ]
      },
      "checked": {
        "type": [
          "string",
          "null"
        ],
        "description": "The latest day a source for these facts was read."
      },
      "glance": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "label": {
              "type": "string"
            },
            "fact": {
              "type": "string"
            },
            "source": {
              "type": "object",
              "properties": {
                "title": {
                  "type": "string"
                },
                "url": {
                  "type": [
                    "string",
                    "null"
                  ]
                },
                "checked": {
                  "type": "string",
                  "description": "The day the source was read, YYYY-MM-DD."
                }
              },
              "required": [
                "title",
                "url",
                "checked"
              ]
            }
          },
          "required": [
            "label",
            "fact",
            "source"
          ]
        }
      },
      "statutes": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "cite": {
              "type": "string"
            },
            "name": {
              "type": "string"
            },
            "line": {
              "type": "string"
            },
            "url": {
              "type": "string",
              "format": "uri"
            },
            "anchor": {
              "type": "string"
            },
            "checked": {
              "type": "string"
            }
          },
          "required": [
            "cite",
            "name",
            "line",
            "url",
            "anchor",
            "checked"
          ]
        }
      },
      "sections": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "heading": {
              "type": "string"
            },
            "text": {
              "type": "string"
            }
          },
          "required": [
            "heading",
            "text"
          ]
        }
      },
      "notCovered": {
        "type": "array",
        "items": {
          "type": "string"
        }
      },
      "faq": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "q": {
              "type": "string"
            },
            "a": {
              "type": "string"
            }
          },
          "required": [
            "q",
            "a"
          ]
        }
      },
      "sources": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "title": {
              "type": "string"
            },
            "url": {
              "type": [
                "string",
                "null"
              ]
            },
            "checked": {
              "type": "string",
              "description": "The day the source was read, YYYY-MM-DD."
            }
          },
          "required": [
            "title",
            "url",
            "checked"
          ]
        }
      },
      "guides": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "code": {
              "type": "string"
            },
            "name": {
              "type": "string"
            },
            "url": {
              "type": "string",
              "format": "uri"
            },
            "apiUrl": {
              "type": "string",
              "format": "uri"
            }
          },
          "required": [
            "code",
            "name",
            "url",
            "apiUrl"
          ]
        }
      },
      "regions": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "code": {
              "type": "string"
            },
            "name": {
              "type": "string"
            },
            "hubLine": {
              "type": "string"
            },
            "url": {
              "type": "string"
            },
            "apiUrl": {
              "type": "string"
            }
          },
          "required": [
            "code",
            "name",
            "url",
            "apiUrl"
          ]
        }
      },
      "url": {
        "type": "string",
        "format": "uri",
        "description": "The custolog.com page this answer comes from. Link to it when you show the answer."
      },
      "attribution": {
        "type": "object",
        "description": "Required credit: link to the custolog.com page in \"url\" when you show the answer.",
        "properties": {
          "required": {
            "type": "boolean"
          },
          "text": {
            "type": "string"
          },
          "url": {
            "type": "string",
            "format": "uri"
          },
          "html": {
            "type": "string"
          }
        },
        "required": [
          "required",
          "text",
          "url",
          "html"
        ]
      },
      "disclaimer": {
        "type": "string",
        "description": "General information, not legal advice. Show it with the answer."
      }
    },
    "required": [
      "apiVersion",
      "level",
      "country",
      "summary",
      "updated",
      "checked",
      "glance",
      "statutes",
      "faq",
      "sources",
      "url",
      "attribution",
      "disclaimer"
    ]
  }
}
```

</details>

### `search_custody_law`: Search custody law

Search the key facts, statute sections, FAQ answers and national sections of every custody law summary by plain words, for example "relocation notice" or "grandparent visitation". Returns at most 10 matches, best first, each with its country, region, the kind of match (glance, statute, faq, section), a short excerpt and the custolog.com page. It matches words, not meaning, and takes no operators. Use get_custody_law once you know the place. Examples: {"query": "relocation notice"}, {"query": "mediation", "country": "us"}.

| Argument | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Words to look for. |
| `country` | string (`us`, `ca`) | no | Optional: search one country only. Country code from list_jurisdictions. |

<details><summary>Input and output schema</summary>

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "minLength": 2,
        "maxLength": 200,
        "description": "Words to look for.",
        "examples": [
          "relocation notice",
          "best interest factors"
        ]
      },
      "country": {
        "type": "string",
        "enum": [
          "us",
          "ca"
        ],
        "description": "Optional: search one country only. Country code from list_jurisdictions.",
        "examples": [
          "us",
          "ca"
        ]
      }
    },
    "required": [
      "query"
    ],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "object",
        "properties": {
          "q": {
            "type": "string"
          },
          "country": {
            "type": [
              "string",
              "null"
            ]
          }
        },
        "required": [
          "q",
          "country"
        ]
      },
      "count": {
        "type": "integer"
      },
      "results": {
        "type": "array",
        "maxItems": 10,
        "items": {
          "type": "object",
          "properties": {
            "country": {
              "type": "string"
            },
            "region": {
              "type": [
                "string",
                "null"
              ]
            },
            "regionName": {
              "type": "string"
            },
            "field": {
              "type": "string",
              "enum": [
                "glance",
                "statute",
                "faq",
                "section"
              ]
            },
            "label": {
              "type": "string"
            },
            "snippet": {
              "type": "string"
            },
            "url": {
              "type": "string",
              "format": "uri"
            }
          },
          "required": [
            "country",
            "region",
            "regionName",
            "field",
            "label",
            "snippet",
            "url"
          ]
        }
      },
      "url": {
        "type": "string",
        "format": "uri",
        "description": "The custolog.com page this answer comes from. Link to it when you show the answer."
      },
      "attribution": {
        "type": "object",
        "description": "Required credit: link to the custolog.com page in \"url\" when you show the answer.",
        "properties": {
          "required": {
            "type": "boolean"
          },
          "text": {
            "type": "string"
          },
          "url": {
            "type": "string",
            "format": "uri"
          },
          "html": {
            "type": "string"
          }
        },
        "required": [
          "required",
          "text",
          "url",
          "html"
        ]
      },
      "disclaimer": {
        "type": "string",
        "description": "General information, not legal advice. Show it with the answer."
      }
    },
    "required": [
      "query",
      "count",
      "results",
      "url",
      "attribution",
      "disclaimer"
    ]
  }
}
```

</details>

### `get_custody_schedule`: Get a custody schedule calendar

Work out a common two-week custody schedule: nights per year with each parent and as a percentage, exchanges per 14 nights, the longest stretch with one parent, and a day-by-day calendar for up to 12 weeks. Patterns: 2-2-3 (2-2-3), 2-2-5-5 (2-2-5-5), 3-4-4-3 (3-4-4-3), alternating-weeks (Alternating weeks), every-other-weekend (Every other weekend). "you" is the parent who has the first night. Holidays and school breaks are not included. The numbers are computed, not looked up. Examples: {"pattern": "2-2-3"}, {"pattern": "alternating-weeks", "start_date": "2027-01-04", "first_night": "other", "weeks": 8}.

| Argument | Type | Required | Description |
|---|---|---|---|
| `pattern` | string (`2-2-3`, `2-2-5-5`, `3-4-4-3`, `alternating-weeks`, `every-other-weekend`) | yes | The schedule pattern. |
| `start_date` | string | no | First night of the calendar, YYYY-MM-DD, within 5 years of today. Omit it to start on a Monday without dates. |
| `first_night` | string (`you`, `other`) | no | Which parent has the first night. |
| `weeks` | integer | no | How many weeks of days to return. |

<details><summary>Input and output schema</summary>

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "pattern": {
        "type": "string",
        "enum": [
          "2-2-3",
          "2-2-5-5",
          "3-4-4-3",
          "alternating-weeks",
          "every-other-weekend"
        ],
        "description": "The schedule pattern.",
        "examples": [
          "2-2-3"
        ]
      },
      "start_date": {
        "type": "string",
        "pattern": "^\\d{4}-\\d{2}-\\d{2}$",
        "description": "First night of the calendar, YYYY-MM-DD, within 5 years of today. Omit it to start on a Monday without dates.",
        "examples": [
          "2027-01-04"
        ]
      },
      "first_night": {
        "type": "string",
        "enum": [
          "you",
          "other"
        ],
        "default": "you",
        "description": "Which parent has the first night."
      },
      "weeks": {
        "type": "integer",
        "minimum": 1,
        "maximum": 12,
        "default": 4,
        "description": "How many weeks of days to return."
      }
    },
    "required": [
      "pattern"
    ],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "pattern": {
        "type": "object",
        "properties": {
          "key": {
            "type": "string"
          },
          "label": {
            "type": "string"
          },
          "cycle": {
            "type": "string",
            "description": "14 nights; Y is the parent with the first night."
          }
        },
        "required": [
          "key",
          "label",
          "cycle"
        ]
      },
      "query": {
        "type": "object",
        "properties": {
          "start_date": {
            "type": [
              "string",
              "null"
            ]
          },
          "first_night": {
            "type": "string"
          },
          "weeks": {
            "type": "integer"
          }
        },
        "required": [
          "start_date",
          "first_night",
          "weeks"
        ]
      },
      "nightsPerYear": {
        "type": "object",
        "properties": {
          "you": {
            "type": "integer"
          },
          "other": {
            "type": "integer"
          },
          "youPercent": {
            "type": "integer"
          },
          "otherPercent": {
            "type": "integer"
          },
          "total": {
            "type": "integer"
          }
        },
        "required": [
          "you",
          "other",
          "youPercent",
          "otherPercent",
          "total"
        ]
      },
      "exchangesPer14Nights": {
        "type": "integer"
      },
      "longestStretchNights": {
        "type": "integer"
      },
      "days": {
        "type": "array",
        "maxItems": 84,
        "items": {
          "type": "object",
          "properties": {
            "day": {
              "type": "integer"
            },
            "date": {
              "type": "string"
            },
            "weekday": {
              "type": "string"
            },
            "with": {
              "type": "string",
              "enum": [
                "you",
                "other"
              ]
            }
          },
          "required": [
            "day",
            "weekday",
            "with"
          ]
        }
      },
      "url": {
        "type": "string",
        "format": "uri",
        "description": "The custolog.com page this answer comes from. Link to it when you show the answer."
      },
      "attribution": {
        "type": "object",
        "description": "Required credit: link to the custolog.com page in \"url\" when you show the answer.",
        "properties": {
          "required": {
            "type": "boolean"
          },
          "text": {
            "type": "string"
          },
          "url": {
            "type": "string",
            "format": "uri"
          },
          "html": {
            "type": "string"
          }
        },
        "required": [
          "required",
          "text",
          "url",
          "html"
        ]
      },
      "disclaimer": {
        "type": "string",
        "description": "General information, not legal advice. Show it with the answer."
      }
    },
    "required": [
      "pattern",
      "query",
      "nightsPerYear",
      "exchangesPer14Nights",
      "longestStretchNights",
      "days",
      "url",
      "attribution",
      "disclaimer"
    ]
  }
}
```

</details>

### `define_custody_term`: Define a custody term

Define a custody or parenting-plan term in plain English (for example "legal custody", "exchange", "parenting plan", "supervised visitation"), with its source and the custolog.com glossary link. If the term is not in the glossary, found is false and the closest terms are returned. Example: {"term": "legal custody"}.

| Argument | Type | Required | Description |
|---|---|---|---|
| `term` | string | yes | The term to define. |

<details><summary>Input and output schema</summary>

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "term": {
        "type": "string",
        "minLength": 1,
        "maxLength": 80,
        "description": "The term to define.",
        "examples": [
          "legal custody"
        ]
      }
    },
    "required": [
      "term"
    ],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "object",
        "properties": {
          "term": {
            "type": "string"
          }
        },
        "required": [
          "term"
        ]
      },
      "found": {
        "type": "boolean"
      },
      "term": {
        "type": "string"
      },
      "definition": {
        "type": "string"
      },
      "source": {
        "type": [
          "object",
          "null"
        ],
        "properties": {
          "title": {
            "type": "string"
          },
          "url": {
            "type": [
              "string",
              "null"
            ]
          },
          "checked": {
            "type": "string",
            "description": "The day the source was read, YYYY-MM-DD."
          }
        },
        "required": [
          "title",
          "url",
          "checked"
        ]
      },
      "closest": {
        "type": "array",
        "maxItems": 5,
        "items": {
          "type": "object",
          "properties": {
            "term": {
              "type": "string"
            },
            "url": {
              "type": "string",
              "format": "uri"
            }
          },
          "required": [
            "term",
            "url"
          ]
        }
      },
      "url": {
        "type": "string",
        "format": "uri",
        "description": "The custolog.com page this answer comes from. Link to it when you show the answer."
      },
      "attribution": {
        "type": "object",
        "description": "Required credit: link to the custolog.com page in \"url\" when you show the answer.",
        "properties": {
          "required": {
            "type": "boolean"
          },
          "text": {
            "type": "string"
          },
          "url": {
            "type": "string",
            "format": "uri"
          },
          "html": {
            "type": "string"
          }
        },
        "required": [
          "required",
          "text",
          "url",
          "html"
        ]
      },
      "disclaimer": {
        "type": "string",
        "description": "General information, not legal advice. Show it with the answer."
      }
    },
    "required": [
      "query",
      "found",
      "closest",
      "url",
      "attribution",
      "disclaimer"
    ]
  }
}
```

</details>

## Limits and privacy

- Free, no key, about 60 requests a minute per IP. No uptime guarantee.
- Requests are not logged or stored.
- When you show a result, link to the custolog.com page in its `url` field.

## Adding a country

When custolog.com adds a country, the server picks it up on its own. This repository then needs a new `version` and `description` in `server.json`, the coverage line at the top of this README, and a new publish to the MCP Registry.

## License

MIT
