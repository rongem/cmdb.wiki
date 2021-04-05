---
title: DCCMDB v2.0
language_tabs: []
toc_footers: []
includes: []
search: true
highlight_theme: darkula
headingLevel: 2

---

<!-- Generator: Widdershins v4.0.1 -->

<h1 id="dccmdb">DCCMDB v2.0</h1>

> Scroll down for example requests and responses.

Base URLs:

* <a href="http://{servername}/">http://{servername}/</a>

    * **servername** - name of the server Default: localhost:8000

* <a href="https://{servername}/">https://{servername}/</a>

    * **servername** - name of the server Default: cmdb-backend

# Authentication

- HTTP Authentication, scheme: bearer 

<h1 id="dccmdb-default">Default</h1>

## get__login

> Code samples

`GET /login`

*Get configured authentication method*

> Example responses

> OK

```
"jwt"
```

```
"ntlm"
```

> default Response

```json
{
  "message": "string"
}
```

<h3 id="get__login-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|
|default|Default|Server error|[error](#schemaerror)|

<aside class="success">
This operation does not require authentication
</aside>

## post__login

> Code samples

`POST /login`

*Authenticate with username and password for JWT. Only available if JWT is the configured method.*

> Body parameter

```json
{
  "accountName": "string",
  "passphrase": "string"
}
```

<h3 id="post__login-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|true|Authentication data|
|» accountName|body|string|false|Account name of the user to authenticate|
|» passphrase|body|string|false|Passphrase of the user|

> Example responses

> 200 Response

```json
{
  "token": "string",
  "userName": "string"
}
```

<h3 id="post__login-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="post__login-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» token|string|false|none|JWT token|
|» userName|string|false|none|Name of the authenticated user.|

<aside class="success">
This operation does not require authentication
</aside>

## post__rest_attributegroup

> Code samples

`POST /rest/attributegroup`

*Create a new attribute group*

> Body parameter

```json
{
  "name": "string"
}
```

<h3 id="post__rest_attributegroup-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[attributeGroupBasic](#schemaattributegroupbasic)|true|Data for the new attribute group|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "name": "string"
}
```

<h3 id="post__rest_attributegroup-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[attributeGroup](#schemaattributegroup)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributegroup_{id}

> Code samples

`GET /rest/attributegroup/{id}`

*Get a single attribute group by id*

<h3 id="get__rest_attributegroup_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string"
}
```

<h3 id="get__rest_attributegroup_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[attributeGroup](#schemaattributegroup)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_attributegroup_{id}

> Code samples

`PUT /rest/attributegroup/{id}`

*Update the attribute group*

> Body parameter

```json
{
  "id": "string",
  "name": "string"
}
```

<h3 id="put__rest_attributegroup_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[attributeGroup](#schemaattributegroup)|true|Atribute group to update|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string"
}
```

<h3 id="put__rest_attributegroup_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[attributeGroup](#schemaattributegroup)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## delete__rest_attributegroup_{id}

> Code samples

`DELETE /rest/attributegroup/{id}`

*Delete the attribute group*

<h3 id="delete__rest_attributegroup_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string"
}
```

<h3 id="delete__rest_attributegroup_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[attributeGroup](#schemaattributegroup)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributegroup_{id}_ItemType{itemTypeId}_CountAttributes

> Code samples

`GET /rest/attributegroup/{id}/ItemType{itemTypeId}/CountAttributes`

*Count attributes that exists in items of the given item type and where the attribute types are in the given attribute groups*

<h3 id="get__rest_attributegroup_{id}_itemtype{itemtypeid}_countattributes-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|
|itemTypeId|path|[mongoid](#schemamongoid)|true|Id of an item type|

> Example responses

> 200 Response

```
0
```

> 401 Response

```json
{
  "message": "string"
}
```

<h3 id="get__rest_attributegroup_{id}_itemtype{itemtypeid}_countattributes-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|integer|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributegroup_{id}_candelete

> Code samples

`GET /rest/attributegroup/{id}/candelete`

*Check, if the given attribute group can be deleted (i. e. is not used in any other context)*

<h3 id="get__rest_attributegroup_{id}_candelete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```
"true"
```

> 401 Response

```json
{
  "message": "string"
}
```

<h3 id="get__rest_attributegroup_{id}_candelete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributegroups

> Code samples

`GET /rest/attributegroups`

*Returns all attribute group objects as an array*

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string"
  }
]
```

<h3 id="get__rest_attributegroups-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_attributegroups-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An attribute group object that handles multiple attribute types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributegroups_inItemType_{id}

> Code samples

`GET /rest/attributegroups/inItemType/{id}`

*Return all attribute group objects that belong to a given item type as an array*

<h3 id="get__rest_attributegroups_initemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string"
  }
]
```

<h3 id="get__rest_attributegroups_initemtype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_attributegroups_initemtype_{id}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An attribute group object that handles multiple attribute types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributegroups_notInItemType_{id}

> Code samples

`GET /rest/attributegroups/notInItemType/{id}`

*Return all attribute group objects that do not belong to the given item type as an array*

<h3 id="get__rest_attributegroups_notinitemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string"
  }
]
```

<h3 id="get__rest_attributegroups_notinitemtype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_attributegroups_notinitemtype_{id}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An attribute group object that handles multiple attribute types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_attributetype

> Code samples

`POST /rest/attributetype`

*Create a new attribute type*

> Body parameter

```json
{
  "name": "string",
  "attributeGroupId": "string",
  "validationExpression": "string"
}
```

<h3 id="post__rest_attributetype-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[attributeTypeBasic](#schemaattributetypebasic)|true|Data for the new attribute type|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "name": "string",
  "attributeGroupId": "string",
  "validationExpression": "string",
  "attributeGroupName": "string"
}
```

<h3 id="post__rest_attributetype-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[attributeType](#schemaattributetype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributetype_{id}

> Code samples

`GET /rest/attributetype/{id}`

*Get a single attribute type by id*

<h3 id="get__rest_attributetype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "attributeGroupId": "string",
  "validationExpression": "string",
  "attributeGroupName": "string"
}
```

<h3 id="get__rest_attributetype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[attributeType](#schemaattributetype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_attributetype_{id}

> Code samples

`PUT /rest/attributetype/{id}`

*Update the attribute type*

> Body parameter

```json
{
  "id": "string",
  "name": "string",
  "attributeGroupId": "string",
  "validationExpression": "string",
  "attributeGroupName": "string"
}
```

<h3 id="put__rest_attributetype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[attributeType](#schemaattributetype)|true|Updated attribute type|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "attributeGroupId": "string",
  "validationExpression": "string",
  "attributeGroupName": "string"
}
```

<h3 id="put__rest_attributetype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[attributeType](#schemaattributetype)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## delete__rest_attributetype_{id}

> Code samples

`DELETE /rest/attributetype/{id}`

*Delete the attribute type*

<h3 id="delete__rest_attributetype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "attributeGroupId": "string",
  "validationExpression": "string",
  "attributeGroupName": "string"
}
```

<h3 id="delete__rest_attributetype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[attributeType](#schemaattributetype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_attributetype_{id}_converttoitemtype

> Code samples

`POST /rest/attributetype/{id}/converttoitemtype`

*Convert attribute type to item type and migrate all attributes of that type to items*

> Body parameter

```json
{
  "newItemTypeName": "string",
  "backColor": "string",
  "connectionTypeId": "string",
  "position": "above",
  "attributeTypesToTransfer": [
    {
      "id": "string"
    }
  ]
}
```

<h3 id="post__rest_attributetype_{id}_converttoitemtype-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|
|body|body|[attributeTypeToItemTypePayload](#schemaattributetypetoitemtypepayload)|true|Updated attribute type|

> Example responses

> 200 Response

```json
{
  "itemType": {
    "id": "string",
    "name": "string",
    "backColor": "string",
    "attributeGroups": [
      {
        "id": "string",
        "name": "string"
      }
    ]
  },
  "items": [
    {
      "id": "string",
      "name": "string",
      "typeId": "string",
      "attributes": [
        {
          "typeId": "string",
          "value": "string"
        }
      ],
      "links": [
        {
          "uri": "string",
          "description": "string"
        }
      ],
      "users": [
        "string"
      ]
    }
  ],
  "connections": [
    {
      "id": "string",
      "typeId": {
        "id": "string"
      },
      "ruleId": {
        "id": "string"
      },
      "upperItem": {
        "id": "string"
      },
      "lowerItem": {
        "id": "string"
      },
      "description": "string"
    }
  ],
  "deletedAttributeType": {
    "id": "string",
    "name": "string",
    "attributeGroupId": "string",
    "validationExpression": "string",
    "attributeGroupName": "string"
  }
}
```

<h3 id="post__rest_attributetype_{id}_converttoitemtype-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[attributeTypeToItemTypeResult](#schemaattributetypetoitemtyperesult)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributetype_{id}_candelete

> Code samples

`GET /rest/attributetype/{id}/candelete`

*Check, if the given attribute type can be deleted (i. e. is not used in any other context)*

<h3 id="get__rest_attributetype_{id}_candelete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```
"true"
```

> 401 Response

```json
{
  "message": "string"
}
```

<h3 id="get__rest_attributetype_{id}_candelete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributetype_{id}_itemAttributes_count

> Code samples

`GET /rest/attributetype/{id}/itemAttributes/count`

*Returns the number of existing attributes of the given attribute type*

<h3 id="get__rest_attributetype_{id}_itemattributes_count-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```
0
```

> 401 Response

```json
{
  "message": "string"
}
```

<h3 id="get__rest_attributetype_{id}_itemattributes_count-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|integer|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributetype_{id}_correspondingValuesOfType

> Code samples

`GET /rest/attributetype/{id}/correspondingValuesOfType`

*Returns those attribute types whose values are coherent to the values of the given attribute type and can therefore be migrated together with the attribute type*

<h3 id="get__rest_attributetype_{id}_correspondingvaluesoftype-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "attributeGroupId": "string",
    "validationExpression": "string",
    "attributeGroupName": "string"
  }
]
```

<h3 id="get__rest_attributetype_{id}_correspondingvaluesoftype-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_attributetype_{id}_correspondingvaluesoftype-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An attribute type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»» name|string|true|none|Unique name of the attribute type|
|»» attributeGroupId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|
|»» attributeGroupName|string|false|none|name of the attribute group to which the attribute type belongs|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributetypes

> Code samples

`GET /rest/attributetypes`

*Return all attribute type objects as an array*

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "attributeGroupId": "string",
    "validationExpression": "string",
    "attributeGroupName": "string"
  }
]
```

<h3 id="get__rest_attributetypes-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_attributetypes-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An attribute type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»» name|string|true|none|Unique name of the attribute type|
|»» attributeGroupId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|
|»» attributeGroupName|string|false|none|name of the attribute group to which the attribute type belongs|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributetypes_forGroup_{id}

> Code samples

`GET /rest/attributetypes/forGroup/{id}`

*Return all attribute type objects that belong to the given attribute group as an array*

<h3 id="get__rest_attributetypes_forgroup_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "attributeGroupId": "string",
    "validationExpression": "string",
    "attributeGroupName": "string"
  }
]
```

<h3 id="get__rest_attributetypes_forgroup_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_attributetypes_forgroup_{id}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An attribute type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»» name|string|true|none|Unique name of the attribute type|
|»» attributeGroupId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|
|»» attributeGroupName|string|false|none|name of the attribute group to which the attribute type belongs|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributetypes_forItemType_{id}

> Code samples

`GET /rest/attributetypes/forItemType/{id}`

*Return all attribute type objects that belong to the given item type as an array*

<h3 id="get__rest_attributetypes_foritemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "attributeGroupId": "string",
    "validationExpression": "string",
    "attributeGroupName": "string"
  }
]
```

<h3 id="get__rest_attributetypes_foritemtype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_attributetypes_foritemtype_{id}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An attribute type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»» name|string|true|none|Unique name of the attribute type|
|»» attributeGroupId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|
|»» attributeGroupName|string|false|none|name of the attribute group to which the attribute type belongs|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_connectiontype

> Code samples

`POST /rest/connectiontype`

*Create a new connection type*

> Body parameter

```json
{
  "name": "string",
  "reverseName": "string"
}
```

<h3 id="post__rest_connectiontype-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[connectionTypeBasic](#schemaconnectiontypebasic)|true|Data for the new connection type|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "name": "string",
  "reverseName": "string"
}
```

<h3 id="post__rest_connectiontype-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[connectionType](#schemaconnectiontype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectiontype_{id}

> Code samples

`GET /rest/connectiontype/{id}`

*Get a single connection type by id*

<h3 id="get__rest_connectiontype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "reverseName": "string"
}
```

<h3 id="get__rest_connectiontype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connectionType](#schemaconnectiontype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_connectiontype_{id}

> Code samples

`PUT /rest/connectiontype/{id}`

*Update the connection type*

> Body parameter

```json
{
  "id": "string",
  "name": "string",
  "reverseName": "string"
}
```

<h3 id="put__rest_connectiontype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[connectionType](#schemaconnectiontype)|true|Updated connection type|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "reverseName": "string"
}
```

<h3 id="put__rest_connectiontype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connectionType](#schemaconnectiontype)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## delete__rest_connectiontype_{id}

> Code samples

`DELETE /rest/connectiontype/{id}`

*Delete the connection type*

<h3 id="delete__rest_connectiontype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "reverseName": "string"
}
```

<h3 id="delete__rest_connectiontype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connectionType](#schemaconnectiontype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectiontype_{id}_candelete

> Code samples

`GET /rest/connectiontype/{id}/candelete`

*Check, if the given connection type can be deleted (i. e. is not used in any other context)*

<h3 id="get__rest_connectiontype_{id}_candelete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
"true"
```

<h3 id="get__rest_connectiontype_{id}_candelete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectiontypes

> Code samples

`GET /rest/connectiontypes`

*Return all connection type objects as an array*

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "reverseName": "string"
  }
]
```

<h3 id="get__rest_connectiontypes-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_connectiontypes-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[A connection type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionTypeBasic](#schemaconnectiontypebasic)|false|none|A connection type object for creating.|
|»» name|string|true|none|Unique name of the connection type when viewing from the upper item|
|»» reverseName|string|true|none|Name of the connection type when viewing from the lower item|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_AllowedDownward_itemtype_{id}

> Code samples

`GET /rest/AllowedDownward/itemtype/{id}`

*Return all connection type objects that can be used with the given item type as upper item type*

<h3 id="get__rest_alloweddownward_itemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "reverseName": "string"
  }
]
```

<h3 id="get__rest_alloweddownward_itemtype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_alloweddownward_itemtype_{id}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[A connection type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionTypeBasic](#schemaconnectiontypebasic)|false|none|A connection type object for creating.|
|»» name|string|true|none|Unique name of the connection type when viewing from the upper item|
|»» reverseName|string|true|none|Name of the connection type when viewing from the lower item|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_itemtype

> Code samples

`POST /rest/itemtype`

*Create a new item type*

> Body parameter

```json
{
  "name": "string",
  "backColor": "string",
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}
```

<h3 id="post__rest_itemtype-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[itemTypeBasic](#schemaitemtypebasic)|true|Data for the new item type|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "name": "string",
  "backColor": "string",
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}
```

<h3 id="post__rest_itemtype-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[itemType](#schemaitemtype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_itemtype_{id}

> Code samples

`GET /rest/itemtype/{id}`

*Get a single item type by id*

<h3 id="get__rest_itemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "backColor": "string",
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}
```

<h3 id="get__rest_itemtype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[itemType](#schemaitemtype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_itemtype_{id}

> Code samples

`PUT /rest/itemtype/{id}`

*Update the item type*

> Body parameter

```json
{
  "id": "string",
  "name": "string",
  "backColor": "string",
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}
```

<h3 id="put__rest_itemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[itemType](#schemaitemtype)|true|Updated item type|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "backColor": "string",
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}
```

<h3 id="put__rest_itemtype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[itemType](#schemaitemtype)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## delete__rest_itemtype_{id}

> Code samples

`DELETE /rest/itemtype/{id}`

*Delete the item type*

<h3 id="delete__rest_itemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "backColor": "string",
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}
```

<h3 id="delete__rest_itemtype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[itemType](#schemaitemtype)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_itemtype_{id}_candelete

> Code samples

`GET /rest/itemtype/{id}/candelete`

*Check, if the given item type can be deleted (i. e. is not used in any other context)*

<h3 id="get__rest_itemtype_{id}_candelete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```
"true"
```

> 401 Response

```json
{
  "message": "string"
}
```

<h3 id="get__rest_itemtype_{id}_candelete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_itemtypes

> Code samples

`GET /rest/itemtypes`

*Returns an array with all item types.*

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "backColor": "string",
    "attributeGroups": [
      {
        "id": "string",
        "name": "string"
      }
    ]
  }
]
```

<h3 id="get__rest_itemtypes-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_itemtypes-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An item type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|
|»» name|string|true|none|Unique name of the item type|
|»» backColor|[color](#schemacolor)(color code)|true|none|Color code of an item type|
|»» attributeGroups|[allOf]|false|none|Attribute groups that are mapped to the item type|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»»»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_itemtypes_forUpper_{id}_connectionType_{connectionType}

> Code samples

`GET /rest/itemtypes/forUpper/{id}/connectionType/{connectionType}`

*Returns the lower item types, that are allowed to be connected to for a given upper item type and connection type, in an array*

<h3 id="get__rest_itemtypes_forupper_{id}_connectiontype_{connectiontype}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|
|connectionType|path|[mongoid](#schemamongoid)|true|Id of the connection type|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "backColor": "string",
    "attributeGroups": [
      {
        "id": "string",
        "name": "string"
      }
    ]
  }
]
```

<h3 id="get__rest_itemtypes_forupper_{id}_connectiontype_{connectiontype}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_itemtypes_forupper_{id}_connectiontype_{connectiontype}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An item type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|
|»» name|string|true|none|Unique name of the item type|
|»» backColor|[color](#schemacolor)(color code)|true|none|Color code of an item type|
|»» attributeGroups|[allOf]|false|none|Attribute groups that are mapped to the item type|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»»»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_itemtypes_forLower_{id}_connectionType_{connectionType}

> Code samples

`GET /rest/itemtypes/forLower/{id}/connectionType/{connectionType}`

*Returns the uppwer item types, that are allowed to be connected to for a given lowper item type and connection type, in an array*

<h3 id="get__rest_itemtypes_forlower_{id}_connectiontype_{connectiontype}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|
|connectionType|path|[mongoid](#schemamongoid)|true|Id of the connection type|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "backColor": "string",
    "attributeGroups": [
      {
        "id": "string",
        "name": "string"
      }
    ]
  }
]
```

<h3 id="get__rest_itemtypes_forlower_{id}_connectiontype_{connectiontype}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_itemtypes_forlower_{id}_connectiontype_{connectiontype}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An item type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|
|»» name|string|true|none|Unique name of the item type|
|»» backColor|[color](#schemacolor)(color code)|true|none|Color code of an item type|
|»» attributeGroups|[allOf]|false|none|Attribute groups that are mapped to the item type|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»»»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_itemtypes_byAllowedAttributeType_{id}

> Code samples

`GET /rest/itemtypes/byAllowedAttributeType/{id}`

*Returns the item types, that have the same attribute group mapped as the given attribute type*

<h3 id="get__rest_itemtypes_byallowedattributetype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "backColor": "string",
    "attributeGroups": [
      {
        "id": "string",
        "name": "string"
      }
    ]
  }
]
```

<h3 id="get__rest_itemtypes_byallowedattributetype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_itemtypes_byallowedattributetype_{id}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[An item type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|
|»» name|string|true|none|Unique name of the item type|
|»» backColor|[color](#schemacolor)(color code)|true|none|Color code of an item type|
|»» attributeGroups|[allOf]|false|none|Attribute groups that are mapped to the item type|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»»»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_connectionrule

> Code samples

`POST /rest/connectionrule`

*Create a new connection rule*

> Body parameter

```json
{
  "upperItemTypeId": "string",
  "connectionTypeId": "string",
  "lowerItemTypeId": "string",
  "maxConnectionsToUpper": 1,
  "maxConnectionsToLower": 1,
  "validationExpression": "string"
}
```

<h3 id="post__rest_connectionrule-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[connectionRuleBasic](#schemaconnectionrulebasic)|true|Data for the new connection rule|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "upperItemTypeId": "string",
  "connectionTypeId": "string",
  "lowerItemTypeId": "string",
  "maxConnectionsToUpper": 1,
  "maxConnectionsToLower": 1,
  "validationExpression": "string"
}
```

<h3 id="post__rest_connectionrule-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[connectionRule](#schemaconnectionrule)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrule_{id}

> Code samples

`GET /rest/connectionrule/{id}`

*Get a single connection rule by id*

<h3 id="get__rest_connectionrule_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "upperItemTypeId": "string",
  "connectionTypeId": "string",
  "lowerItemTypeId": "string",
  "maxConnectionsToUpper": 1,
  "maxConnectionsToLower": 1,
  "validationExpression": "string"
}
```

<h3 id="get__rest_connectionrule_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connectionRule](#schemaconnectionrule)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_connectionrule_{id}

> Code samples

`PUT /rest/connectionrule/{id}`

*Update the connection rule*

> Body parameter

```json
{
  "id": "string",
  "upperItemTypeId": "string",
  "connectionTypeId": "string",
  "lowerItemTypeId": "string",
  "maxConnectionsToUpper": 1,
  "maxConnectionsToLower": 1,
  "validationExpression": "string"
}
```

<h3 id="put__rest_connectionrule_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[connectionRule](#schemaconnectionrule)|true|Updated connection rule|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "upperItemTypeId": "string",
  "connectionTypeId": "string",
  "lowerItemTypeId": "string",
  "maxConnectionsToUpper": 1,
  "maxConnectionsToLower": 1,
  "validationExpression": "string"
}
```

<h3 id="put__rest_connectionrule_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connectionRule](#schemaconnectionrule)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|conflict with existing entities|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## delete__rest_connectionrule_{id}

> Code samples

`DELETE /rest/connectionrule/{id}`

*Delete the connection rule*

<h3 id="delete__rest_connectionrule_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "upperItemTypeId": "string",
  "connectionTypeId": "string",
  "lowerItemTypeId": "string",
  "maxConnectionsToUpper": 1,
  "maxConnectionsToLower": 1,
  "validationExpression": "string"
}
```

<h3 id="delete__rest_connectionrule_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connectionRule](#schemaconnectionrule)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrule_{id}_candelete

> Code samples

`GET /rest/connectionrule/{id}/candelete`

*Check, if the given connection rule can be deleted (i. e. is not used in any other context)*

<h3 id="get__rest_connectionrule_{id}_candelete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```
"true"
```

> 401 Response

```json
{
  "message": "string"
}
```

<h3 id="get__rest_connectionrule_{id}_candelete-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrule_{id}_connections_count

> Code samples

`GET /rest/connectionrule/{id}/connections/count`

*Returns the number of existing connections of the given connection rule*

<h3 id="get__rest_connectionrule_{id}_connections_count-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```
0
```

> 401 Response

```json
{
  "message": "string"
}
```

<h3 id="get__rest_connectionrule_{id}_connections_count-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|integer|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrule_upperItemType_{upperId}_connectionType_{connectionType}_lowerItemType_{lowerId}

> Code samples

`GET /rest/connectionrule/upperItemType/{upperId}/connectionType/{connectionType}/lowerItemType/{lowerId}`

*Returns a single connection rule defined by its unique content.*

<h3 id="get__rest_connectionrule_upperitemtype_{upperid}_connectiontype_{connectiontype}_loweritemtype_{lowerid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|upperId|path|[mongoid](#schemamongoid)|true|Id of the upper item or item type|
|connectionType|path|[mongoid](#schemamongoid)|true|Id of the connection type|
|lowerId|path|[mongoid](#schemamongoid)|true|Id of the lower item or item type|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "upperItemTypeId": "string",
    "connectionTypeId": "string",
    "lowerItemTypeId": "string",
    "maxConnectionsToUpper": 1,
    "maxConnectionsToLower": 1,
    "validationExpression": "string"
  }
]
```

<h3 id="get__rest_connectionrule_upperitemtype_{upperid}_connectiontype_{connectiontype}_loweritemtype_{lowerid}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_connectionrule_upperitemtype_{upperid}_connectiontype_{connectiontype}_loweritemtype_{lowerid}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[A connection rule object. It allows connections between items of two different types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» connectionTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» lowerItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules

> Code samples

`GET /rest/connectionrules`

*Return all connection rule objects as an array*

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "upperItemTypeId": "string",
    "connectionTypeId": "string",
    "lowerItemTypeId": "string",
    "maxConnectionsToUpper": 1,
    "maxConnectionsToLower": 1,
    "validationExpression": "string"
  }
]
```

<h3 id="get__rest_connectionrules-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_connectionrules-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[A connection rule object. It allows connections between items of two different types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» connectionTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» lowerItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules_forItemType_{id}

> Code samples

`GET /rest/connectionrules/forItemType/{id}`

*Return all connection rule objects that belong to the given item type in any position as an array*

<h3 id="get__rest_connectionrules_foritemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "upperItemTypeId": "string",
    "connectionTypeId": "string",
    "lowerItemTypeId": "string",
    "maxConnectionsToUpper": 1,
    "maxConnectionsToLower": 1,
    "validationExpression": "string"
  }
]
```

<h3 id="get__rest_connectionrules_foritemtype_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_connectionrules_foritemtype_{id}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[A connection rule object. It allows connections between items of two different types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» connectionTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» lowerItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules_forUpperItemType_{upperId}_forLowerItemType_{lowerId}

> Code samples

`GET /rest/connectionrules/forUpperItemType/{upperId}/forLowerItemType/{lowerId}`

*Returns all connection rules that exists between two item types as an array*

<h3 id="get__rest_connectionrules_forupperitemtype_{upperid}_forloweritemtype_{lowerid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|upperId|path|[mongoid](#schemamongoid)|true|Id of the upper item or item type|
|lowerId|path|[mongoid](#schemamongoid)|true|Id of the lower item or item type|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "upperItemTypeId": "string",
    "connectionTypeId": "string",
    "lowerItemTypeId": "string",
    "maxConnectionsToUpper": 1,
    "maxConnectionsToLower": 1,
    "validationExpression": "string"
  }
]
```

<h3 id="get__rest_connectionrules_forupperitemtype_{upperid}_forloweritemtype_{lowerid}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_connectionrules_forupperitemtype_{upperid}_forloweritemtype_{lowerid}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[A connection rule object. It allows connections between items of two different types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» connectionTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» lowerItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules_forUpperItemType_{upperId}

> Code samples

`GET /rest/connectionrules/forUpperItemType/{upperId}`

*Returns all connection rules that contain the given upper item type*

<h3 id="get__rest_connectionrules_forupperitemtype_{upperid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|upperId|path|[mongoid](#schemamongoid)|true|Id of the upper item or item type|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "upperItemTypeId": "string",
    "connectionTypeId": "string",
    "lowerItemTypeId": "string",
    "maxConnectionsToUpper": 1,
    "maxConnectionsToLower": 1,
    "validationExpression": "string"
  }
]
```

<h3 id="get__rest_connectionrules_forupperitemtype_{upperid}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_connectionrules_forupperitemtype_{upperid}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[A connection rule object. It allows connections between items of two different types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» connectionTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» lowerItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules_forLowerItemType_{lowerId}

> Code samples

`GET /rest/connectionrules/forLowerItemType/{lowerId}`

*Returns all connection rules that that contain the given lower item type*

<h3 id="get__rest_connectionrules_forloweritemtype_{lowerid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|lowerId|path|[mongoid](#schemamongoid)|true|Id of the lower item or item type|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "upperItemTypeId": "string",
    "connectionTypeId": "string",
    "lowerItemTypeId": "string",
    "maxConnectionsToUpper": 1,
    "maxConnectionsToLower": 1,
    "validationExpression": "string"
  }
]
```

<h3 id="get__rest_connectionrules_forloweritemtype_{lowerid}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_connectionrules_forloweritemtype_{lowerid}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|[A connection rule object. It allows connections between items of two different types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» connectionTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» lowerItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_metaData

> Code samples

`GET /rest/metaData`

*Return all meta data objects in one huge object, for performance reasons*

> Example responses

> 200 Response

```json
{
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ],
  "attributeTypes": [
    {
      "id": "string",
      "name": "string",
      "attributeGroupId": "string",
      "validationExpression": "string",
      "attributeGroupName": "string"
    }
  ],
  "connectionTypes": [
    {
      "id": "string",
      "name": "string",
      "reverseName": "string"
    }
  ],
  "itemTypes": [
    {
      "id": "string",
      "name": "string",
      "backColor": "string",
      "attributeGroups": [
        {
          "id": "string",
          "name": "string"
        }
      ]
    }
  ],
  "connectionRules": [
    {
      "id": "string",
      "upperItemTypeId": "string",
      "connectionTypeId": "string",
      "lowerItemTypeId": "string",
      "maxConnectionsToUpper": 1,
      "maxConnectionsToLower": 1,
      "validationExpression": "string"
    }
  ],
  "userRole": 0,
  "userName": "string"
}
```

<h3 id="get__rest_metadata-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_metadata-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» attributeGroups|[allOf]|false|none|[An attribute group object that handles multiple attribute types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»»» name|string|true|none|Unique name of the attribute group|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» attributeTypes|[allOf]|false|none|[An attribute type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»»» name|string|true|none|Unique name of the attribute type|
|»»» attributeGroupId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|object|false|none|none|
|»»» attributeGroupName|string|false|none|name of the attribute group to which the attribute type belongs|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» connectionTypes|[allOf]|false|none|[A connection type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[connectionTypeBasic](#schemaconnectiontypebasic)|false|none|A connection type object for creating.|
|»»» name|string|true|none|Unique name of the connection type when viewing from the upper item|
|»»» reverseName|string|true|none|Name of the connection type when viewing from the lower item|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» itemTypes|[allOf]|false|none|[An item type object.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|
|»»» name|string|true|none|Unique name of the item type|
|»»» backColor|[color](#schemacolor)(color code)|true|none|Color code of an item type|
|»»» attributeGroups|[allOf]|false|none|Attribute groups that are mapped to the item type|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» connectionRules|[allOf]|false|none|[A connection rule object. It allows connections between items of two different types.]|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»»» upperItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» connectionTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» lowerItemTypeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» userRole|integer|false|none|none|
|» userName|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|userRole|0|
|userRole|1|
|userRole|2|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_user

> Code samples

`POST /rest/user`

*Create credential*

> Body parameter

```json
{
  "accountName": "string",
  "role": 0,
  "passphrase": "string"
}
```

<h3 id="post__rest_user-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[credential](#schemacredential)|true|Data for the new user|

> Example responses

> 201 Response

```json
{
  "accountName": "string",
  "role": 0,
  "roleName": "Reader"
}
```

<h3 id="post__rest_user-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[userInfo](#schemauserinfo)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_user

> Code samples

`PUT /rest/user`

*Update credential*

> Body parameter

```json
{
  "accountName": "string",
  "role": 0,
  "passphrase": "string"
}
```

<h3 id="put__rest_user-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[credential](#schemacredential)|true|Updated user data|

> Example responses

> 200 Response

```json
{
  "accountName": "string",
  "role": 0,
  "roleName": "Reader"
}
```

<h3 id="put__rest_user-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[userInfo](#schemauserinfo)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_user_current

> Code samples

`GET /rest/user/current`

*Returns information about the user currently authenticated*

> Example responses

> 200 Response

```json
{
  "accountName": "string",
  "role": 0,
  "roleName": "Reader"
}
```

<h3 id="get__rest_user_current-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[userInfo](#schemauserinfo)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_user_role

> Code samples

`GET /rest/user/role`

*Returns the role of the currently authenticated user*

> Example responses

> 200 Response

```json
0
```

<h3 id="get__rest_user_role-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|integer|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_users

> Code samples

`GET /rest/users`

*Returns all users as an array*

> Example responses

> 200 Response

```json
[
  {
    "accountName": "string",
    "role": 0,
    "roleName": "Reader"
  }
]
```

<h3 id="get__rest_users-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_users-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[userInfo](#schemauserinfo)]|false|none|[Object with data about a user]|
|» accountName|string|true|none|Account name of the user|
|» role|number|true|none|User role: 0 - Reader, 1 - Editor, 2 - Administrator|
|» roleName|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|role|0|
|role|1|
|role|2|
|roleName|Reader|
|roleName|Editor|
|roleName|Administrator|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_users_search_{text}

> Code samples

`GET /rest/users/search/{text}`

*Returns a list of users where the account name matches a part of the given text.*

<h3 id="get__rest_users_search_{text}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|text|path|string|true|search text|

> Example responses

> 200 Response

```json
[
  {
    "accountName": "string",
    "role": 0,
    "roleName": "Reader"
  }
]
```

<h3 id="get__rest_users_search_{text}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_users_search_{text}-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[userInfo](#schemauserinfo)]|false|none|[Object with data about a user]|
|» accountName|string|true|none|Account name of the user|
|» role|number|true|none|User role: 0 - Reader, 1 - Editor, 2 - Administrator|
|» roleName|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|role|0|
|role|1|
|role|2|
|roleName|Reader|
|roleName|Editor|
|roleName|Administrator|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_configurationItem

> Code samples

`POST /rest/configurationItem`

*Create a new Configuration item*

> Body parameter

```json
{
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="post__rest_configurationitem-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[configurationItemBasic](#schemaconfigurationitembasic)|true|Data for the new configuration item|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="post__rest_configurationitem-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[configurationItem](#schemaconfigurationitem)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_configurationItem_full

> Code samples

`POST /rest/configurationItem/full`

*Create a new Configuration item with connections*

> Body parameter

```json
{
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ],
  "connectionsToUpper": [
    {
      "ruleId": "string",
      "typeId": "string",
      "targetId": "string",
      "description": "string"
    }
  ],
  "connectionsToLower": [
    {
      "ruleId": "string",
      "typeId": "string",
      "targetId": "string",
      "description": "string"
    }
  ]
}
```

<h3 id="post__rest_configurationitem_full-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|true|Data for the new configuration item|
|» name|body|string|true|Name of the configuration item, unique for each item type|
|» typeId|body|[mongoid](#schemamongoid)(mongo id)|true|Unique id|
|» attributes|body|[object]|false|Attributes of the item|
|»» typeId|body|[mongoid](#schemamongoid)(mongo id)|false|Unique id|
|»» value|body|string|false|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|» links|body|[object]|false|Links to external websites for the item|
|»» uri|body|string(url)|false|Url of the link, must be http or https|
|»» description|body|string|false|Description for the uri|
|» users|body|[string]|false|List of the users that are responsible for the item, i.e. are able to change it|
|» connectionsToUpper|body|[object]|false|Data for full connections to create|
|»» ruleId|body|[mongoid](#schemamongoid)(mongo id)|false|Unique id|
|»» typeId|body|[mongoid](#schemamongoid)(mongo id)|false|Unique id|
|»» targetId|body|[mongoid](#schemamongoid)(mongo id)|false|Unique id|
|»» description|body|string|false|Connection description, must match the validation expression of the rule.|
|» connectionsToLower|body|[object]|false|Data for full connections to create|
|»» ruleId|body|[mongoid](#schemamongoid)(mongo id)|false|Unique id|
|»» typeId|body|[mongoid](#schemamongoid)(mongo id)|false|Unique id|
|»» targetId|body|[mongoid](#schemamongoid)(mongo id)|false|Unique id|
|»» description|body|string|false|Connection description, must match the validation expression of the rule.|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ],
  "connectionsToLower": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "type": "string",
      "targetId": "string",
      "targetTypeId": "string",
      "targetName": "string",
      "targetColor": "string",
      "description": "string"
    }
  ],
  "connectionsToUpper": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "type": "string",
      "targetId": "string",
      "targetTypeId": "string",
      "targetName": "string",
      "targetColor": "string",
      "description": "string"
    }
  ]
}
```

<h3 id="post__rest_configurationitem_full-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[fullConfigurationItem](#schemafullconfigurationitem)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationItem_{id}

> Code samples

`GET /rest/configurationItem/{id}`

*Get a single configuration item by id*

<h3 id="get__rest_configurationitem_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="get__rest_configurationitem_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[configurationItem](#schemaconfigurationitem)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_configurationItem_{id}

> Code samples

`PUT /rest/configurationItem/{id}`

*Update the configuration item*

> Body parameter

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="put__rest_configurationitem_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[configurationItem](#schemaconfigurationitem)|true|Updated configuration item|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="put__rest_configurationitem_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[configurationItem](#schemaconfigurationitem)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## delete__rest_configurationItem_{id}

> Code samples

`DELETE /rest/configurationItem/{id}`

*Delete the configuration item type*

<h3 id="delete__rest_configurationitem_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="delete__rest_configurationitem_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[configurationItem](#schemaconfigurationitem)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_configurationItem_{id}_Search

> Code samples

`POST /rest/configurationItem/{id}/Search`

*Search for specific items along connections, beginning at the given configuration item type*

> Body parameter

```json
{
  "itemTypeId": "string",
  "maxLevels": 1,
  "searchDirection": "up",
  "extraSearch": {
    "nameOrValue": "string",
    "itemTypeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "connectionsToUpper": [
      {
        "connectionTypeId": "string",
        "itemTypeId": "string",
        "count": "0"
      }
    ],
    "connectionsToLower": [
      {
        "connectionTypeId": "string",
        "itemTypeId": "string",
        "count": "0"
      }
    ],
    "changedAfter": "2019-08-24",
    "changedBefore": "2019-08-24",
    "responsibleUser": "string"
  }
}
```

<h3 id="post__rest_configurationitem_{id}_search-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|
|body|body|[neighborSearch](#schemaneighborsearch)|true|Content for the search criteria|

> Example responses

> 200 Response

```json
[
  {
    "level": 0,
    "path": "string",
    "direction": -1,
    "id": {
      "id": "string"
    },
    "item": {
      "id": "string",
      "name": "string",
      "typeId": "string",
      "attributes": [
        {
          "typeId": "string",
          "value": "string"
        }
      ],
      "links": [
        {
          "uri": "string",
          "description": "string"
        }
      ],
      "users": [
        "string"
      ]
    },
    "fullItem": {
      "id": "string",
      "name": "string",
      "typeId": "string",
      "attributes": [
        {
          "typeId": "string",
          "value": "string"
        }
      ],
      "links": [
        {
          "uri": "string",
          "description": "string"
        }
      ],
      "users": [
        "string"
      ],
      "connectionsToLower": [
        {
          "id": "string",
          "ruleId": "string",
          "typeId": "string",
          "type": "string",
          "targetId": "string",
          "targetTypeId": "string",
          "targetName": "string",
          "targetColor": "string",
          "description": "string"
        }
      ],
      "connectionsToUpper": [
        {
          "id": "string",
          "ruleId": "string",
          "typeId": "string",
          "type": "string",
          "targetId": "string",
          "targetTypeId": "string",
          "targetName": "string",
          "targetColor": "string",
          "description": "string"
        }
      ]
    }
  }
]
```

<h3 id="post__rest_configurationitem_{id}_search-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="post__rest_configurationitem_{id}_search-responseschema">Response Schema</h3>

Status Code **200**

*Array with an object of items that were found.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[neighborItem](#schemaneighboritem)]|false|none|Array with an object of items that were found.|
|» level|integer|true|none|Levels apart from the origin item|
|» path|string|true|none|Path from the origin item that leads to this item|
|» direction|integer|true|none|Direction, in which the path was created. -1 = up, 0 = both, 1 = down|
|» id|[id](#schemaid)|true|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|» item|any|true|none|A configuration item object|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»»» name|string|true|none|Name of the configuration item, unique for each item type|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» attributes|[object]|false|none|Attributes of the item|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»»» links|[object]|false|none|Links to external websites for the item|
|»»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»»» description|string|false|none|Description for the uri|
|»»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» fullItem|any|true|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|any|false|none|A configuration item object|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|object|false|none|none|
|»»» connectionsToLower|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|
|»»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»»» ruleId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» type|string|false|none|Name of the connection type in the target's direction, i.e. forward for connections to lower and reverse for connections to upper.|
|»»»» targetId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»»» targetTypeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» targetName|string|false|none|Name of the target configuration item.|
|»»»» targetColor|[color](#schemacolor)(color code)|false|none|Color code of an item type|
|»»»» description|string|true|none|Connection description, must match the validation expression of the rule.|
|»»» connectionsToUpper|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|

#### Enumerated Values

|Property|Value|
|---|---|
|direction|-1|
|direction|0|
|direction|1|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationItem_{id}_full

> Code samples

`GET /rest/configurationItem/{id}/full`

*Get a configuration item with connections by id*

<h3 id="get__rest_configurationitem_{id}_full-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ],
  "connectionsToLower": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "type": "string",
      "targetId": "string",
      "targetTypeId": "string",
      "targetName": "string",
      "targetColor": "string",
      "description": "string"
    }
  ],
  "connectionsToUpper": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "type": "string",
      "targetId": "string",
      "targetTypeId": "string",
      "targetName": "string",
      "targetColor": "string",
      "description": "string"
    }
  ]
}
```

<h3 id="get__rest_configurationitem_{id}_full-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[fullConfigurationItem](#schemafullconfigurationitem)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationItem_{id}_history

> Code samples

`GET /rest/configurationItem/{id}/history`

*Get a configuration item's history by id, even for deleted items*

<h3 id="get__rest_configurationitem_{id}_history-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "item": {
    "id": "string",
    "typeId": "string",
    "type": "string",
    "lastChange": "2019-08-24",
    "changedBy": "string",
    "deleted": true,
    "oldVersions": [
      {
        "name": "string",
        "type": "string",
        "changedAt": "2019-08-24",
        "attributes": [
          {
            "typeId": "string",
            "type": "string",
            "value": "string"
          }
        ],
        "links": [
          {
            "uri": "string",
            "description": "string"
          }
        ]
      }
    ]
  },
  "connectionsToLower": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "typeName": "string",
      "reverseName": "string",
      "upperItemId": "string",
      "lowerItemId": "string",
      "lastChange": "2019-08-24",
      "deleted": true,
      "descriptions": [
        "string"
      ]
    }
  ],
  "connectionsToUpper": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "typeName": "string",
      "reverseName": "string",
      "upperItemId": "string",
      "lowerItemId": "string",
      "lastChange": "2019-08-24",
      "descriptions": [
        "string"
      ]
    }
  ]
}
```

<h3 id="get__rest_configurationitem_{id}_history-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[itemHistory](#schemaitemhistory)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitem_type_{itemTypeId}_name_{name}

> Code samples

`GET /rest/configurationitem/type/{itemTypeId}/name/{name}`

*Returns an item that matches the given item type and name.*

<h3 id="get__rest_configurationitem_type_{itemtypeid}_name_{name}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|itemTypeId|path|[mongoid](#schemamongoid)|true|Id of an item type|
|name|path|string|true|name of an item or type|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="get__rest_configurationitem_type_{itemtypeid}_name_{name}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[configurationItem](#schemaconfigurationitem)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_configurationItem_{id}_responsibility

> Code samples

`POST /rest/configurationItem/{id}/responsibility`

*Take responsibility for the item.*

<h3 id="post__rest_configurationitem_{id}_responsibility-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="post__rest_configurationitem_{id}_responsibility-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[configurationItem](#schemaconfigurationitem)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## delete__rest_configurationItem_{id}_responsibility

> Code samples

`DELETE /rest/configurationItem/{id}/responsibility`

*Abandon responsibility for the item.*

<h3 id="delete__rest_configurationitem_{id}_responsibility-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}
```

<h3 id="delete__rest_configurationitem_{id}_responsibility-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[configurationItem](#schemaconfigurationitem)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationItem_{id}_connections

> Code samples

`GET /rest/configurationItem/{id}/connections`

*Get a configuration item's connections*

<h3 id="get__rest_configurationitem_{id}_connections-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "item": {
      "id": "string",
      "typeId": "string",
      "type": "string",
      "lastChange": "2019-08-24",
      "changedBy": "string",
      "deleted": true,
      "oldVersions": [
        {
          "name": "string",
          "type": "string",
          "changedAt": "2019-08-24",
          "attributes": [
            {
              "typeId": "string",
              "type": "string",
              "value": "string"
            }
          ],
          "links": [
            {
              "uri": "string",
              "description": "string"
            }
          ]
        }
      ]
    },
    "connectionsToLower": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "typeName": "string",
        "reverseName": "string",
        "upperItemId": "string",
        "lowerItemId": "string",
        "lastChange": "2019-08-24",
        "deleted": true,
        "descriptions": [
          "string"
        ]
      }
    ],
    "connectionsToUpper": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "typeName": "string",
        "reverseName": "string",
        "upperItemId": "string",
        "lowerItemId": "string",
        "lastChange": "2019-08-24",
        "descriptions": [
          "string"
        ]
      }
    ]
  }
]
```

<h3 id="get__rest_configurationitem_{id}_connections-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitem_{id}_connections-responseschema">Response Schema</h3>

Status Code **200**

*Array with connection objects belonging to the given item*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[itemHistory](#schemaitemhistory)]|false|none|Array with connection objects belonging to the given item|
|» item|object|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» type|string|false|none|Name of the item type.|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» changedBy|string|false|none|Account name of the changing person|
|»» deleted|boolean|false|none|Whether the original item was deleted.|
|»» oldVersions|[object]|false|none|Data objects with all old versions of the item.|
|»»» name|string|false|none|Historic name of the item.|
|»»» type|string|false|none|Historic type name of the item.|
|»»» changedAt|[date](#schemadate)(date)|false|none|none|
|»»» attributes|[object]|false|none|Array with attribute objects.|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» type|string|false|none|Historic type name of the attribute.|
|»»»» value|string|false|none|Historic value of the attribute.|
|»»» links|[object]|false|none|Array with hyperlinks.|
|»»»» uri|string|false|none|Historic link address.|
|»»»» description|string|false|none|Historic link description.|
|» connectionsToLower|[object]|false|none|Array of objects with historic connections that belonged to the item as upper item.|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» ruleId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeName|string|false|none|Historic name of the connection type.|
|»» reverseName|string|false|none|Historic reverse name of the connection type for the reverse direction.|
|»» upperItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lowerItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» deleted|boolean|false|none|Whether the original connections was deleted|
|»» descriptions|[string]|false|none|List of the historic descriptions of the connections, since only that can be changed.|
|» connectionsToUpper|[object]|false|none|Array of objects with historic connections that belonged to the item as lower item.|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» ruleId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeName|string|false|none|Historic name of the connection type.|
|»» reverseName|string|false|none|Historic reverse name of the connection type for the reverse direction.|
|»» upperItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lowerItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» descriptions|[string]|false|none|List of the historic descriptions of the connections, since only that can be changed.|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationItem_{id}_connections_toUpper

> Code samples

`GET /rest/configurationItem/{id}/connections/toUpper`

*Get a configuration item's connections to items above the current*

<h3 id="get__rest_configurationitem_{id}_connections_toupper-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "item": {
      "id": "string",
      "typeId": "string",
      "type": "string",
      "lastChange": "2019-08-24",
      "changedBy": "string",
      "deleted": true,
      "oldVersions": [
        {
          "name": "string",
          "type": "string",
          "changedAt": "2019-08-24",
          "attributes": [
            {
              "typeId": "string",
              "type": "string",
              "value": "string"
            }
          ],
          "links": [
            {
              "uri": "string",
              "description": "string"
            }
          ]
        }
      ]
    },
    "connectionsToLower": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "typeName": "string",
        "reverseName": "string",
        "upperItemId": "string",
        "lowerItemId": "string",
        "lastChange": "2019-08-24",
        "deleted": true,
        "descriptions": [
          "string"
        ]
      }
    ],
    "connectionsToUpper": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "typeName": "string",
        "reverseName": "string",
        "upperItemId": "string",
        "lowerItemId": "string",
        "lastChange": "2019-08-24",
        "descriptions": [
          "string"
        ]
      }
    ]
  }
]
```

<h3 id="get__rest_configurationitem_{id}_connections_toupper-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitem_{id}_connections_toupper-responseschema">Response Schema</h3>

Status Code **200**

*Array with connection objects belonging to the given item*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[itemHistory](#schemaitemhistory)]|false|none|Array with connection objects belonging to the given item|
|» item|object|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» type|string|false|none|Name of the item type.|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» changedBy|string|false|none|Account name of the changing person|
|»» deleted|boolean|false|none|Whether the original item was deleted.|
|»» oldVersions|[object]|false|none|Data objects with all old versions of the item.|
|»»» name|string|false|none|Historic name of the item.|
|»»» type|string|false|none|Historic type name of the item.|
|»»» changedAt|[date](#schemadate)(date)|false|none|none|
|»»» attributes|[object]|false|none|Array with attribute objects.|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» type|string|false|none|Historic type name of the attribute.|
|»»»» value|string|false|none|Historic value of the attribute.|
|»»» links|[object]|false|none|Array with hyperlinks.|
|»»»» uri|string|false|none|Historic link address.|
|»»»» description|string|false|none|Historic link description.|
|» connectionsToLower|[object]|false|none|Array of objects with historic connections that belonged to the item as upper item.|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» ruleId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeName|string|false|none|Historic name of the connection type.|
|»» reverseName|string|false|none|Historic reverse name of the connection type for the reverse direction.|
|»» upperItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lowerItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» deleted|boolean|false|none|Whether the original connections was deleted|
|»» descriptions|[string]|false|none|List of the historic descriptions of the connections, since only that can be changed.|
|» connectionsToUpper|[object]|false|none|Array of objects with historic connections that belonged to the item as lower item.|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» ruleId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeName|string|false|none|Historic name of the connection type.|
|»» reverseName|string|false|none|Historic reverse name of the connection type for the reverse direction.|
|»» upperItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lowerItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» descriptions|[string]|false|none|List of the historic descriptions of the connections, since only that can be changed.|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationItem_{id}_connections_toLower

> Code samples

`GET /rest/configurationItem/{id}/connections/toLower`

*Get a configuration item's connections below the current item*

<h3 id="get__rest_configurationitem_{id}_connections_tolower-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
[
  {
    "item": {
      "id": "string",
      "typeId": "string",
      "type": "string",
      "lastChange": "2019-08-24",
      "changedBy": "string",
      "deleted": true,
      "oldVersions": [
        {
          "name": "string",
          "type": "string",
          "changedAt": "2019-08-24",
          "attributes": [
            {
              "typeId": "string",
              "type": "string",
              "value": "string"
            }
          ],
          "links": [
            {
              "uri": "string",
              "description": "string"
            }
          ]
        }
      ]
    },
    "connectionsToLower": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "typeName": "string",
        "reverseName": "string",
        "upperItemId": "string",
        "lowerItemId": "string",
        "lastChange": "2019-08-24",
        "deleted": true,
        "descriptions": [
          "string"
        ]
      }
    ],
    "connectionsToUpper": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "typeName": "string",
        "reverseName": "string",
        "upperItemId": "string",
        "lowerItemId": "string",
        "lastChange": "2019-08-24",
        "descriptions": [
          "string"
        ]
      }
    ]
  }
]
```

<h3 id="get__rest_configurationitem_{id}_connections_tolower-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitem_{id}_connections_tolower-responseschema">Response Schema</h3>

Status Code **200**

*Array with connection objects belonging to the given item*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[itemHistory](#schemaitemhistory)]|false|none|Array with connection objects belonging to the given item|
|» item|object|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» type|string|false|none|Name of the item type.|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» changedBy|string|false|none|Account name of the changing person|
|»» deleted|boolean|false|none|Whether the original item was deleted.|
|»» oldVersions|[object]|false|none|Data objects with all old versions of the item.|
|»»» name|string|false|none|Historic name of the item.|
|»»» type|string|false|none|Historic type name of the item.|
|»»» changedAt|[date](#schemadate)(date)|false|none|none|
|»»» attributes|[object]|false|none|Array with attribute objects.|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» type|string|false|none|Historic type name of the attribute.|
|»»»» value|string|false|none|Historic value of the attribute.|
|»»» links|[object]|false|none|Array with hyperlinks.|
|»»»» uri|string|false|none|Historic link address.|
|»»»» description|string|false|none|Historic link description.|
|» connectionsToLower|[object]|false|none|Array of objects with historic connections that belonged to the item as upper item.|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» ruleId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeName|string|false|none|Historic name of the connection type.|
|»» reverseName|string|false|none|Historic reverse name of the connection type for the reverse direction.|
|»» upperItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lowerItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» deleted|boolean|false|none|Whether the original connections was deleted|
|»» descriptions|[string]|false|none|List of the historic descriptions of the connections, since only that can be changed.|
|» connectionsToUpper|[object]|false|none|Array of objects with historic connections that belonged to the item as lower item.|
|»» id|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» ruleId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» typeName|string|false|none|Historic name of the connection type.|
|»» reverseName|string|false|none|Historic reverse name of the connection type for the reverse direction.|
|»» upperItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lowerItemId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»» lastChange|[date](#schemadate)(date)|false|none|none|
|»» descriptions|[string]|false|none|List of the historic descriptions of the connections, since only that can be changed.|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationItems

> Code samples

`GET /rest/configurationItems`

*Get all configuration items*

<h3 id="get__rest_configurationitems-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|Starting page for retrieving items, in portions of 1000 at max|

> Example responses

> 200 Response

```json
{
  "items": [
    {
      "id": "string",
      "name": "string",
      "typeId": "string",
      "attributes": [
        {
          "typeId": "string",
          "value": "string"
        }
      ],
      "links": [
        {
          "uri": "string",
          "description": "string"
        }
      ],
      "users": [
        "string"
      ]
    }
  ],
  "totalItems": 0
}
```

<h3 id="get__rest_configurationitems-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems-responseschema">Response Schema</h3>

Status Code **200**

*Returns a portion of the whole number of configuration items.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» items|[allOf]|false|none|Array with connection objects belonging to the given item|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»»» name|string|true|none|Name of the configuration item, unique for each item type|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» attributes|[object]|false|none|Attributes of the item|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»»» links|[object]|false|none|Links to external websites for the item|
|»»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»»» description|string|false|none|Description for the uri|
|»»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» totalItems|integer|false|none|Number of all items to be found. If it is greater than the count of the items array, then more pages can be retrieved.|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationItems_full

> Code samples

`GET /rest/configurationItems/full`

*Get all configuration items*

<h3 id="get__rest_configurationitems_full-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|Starting page for retrieving items, in portions of 1000 at max|

> Example responses

> 200 Response

```json
{
  "items": [
    {
      "id": "string",
      "name": "string",
      "typeId": "string",
      "attributes": [
        {
          "typeId": "string",
          "value": "string"
        }
      ],
      "links": [
        {
          "uri": "string",
          "description": "string"
        }
      ],
      "users": [
        "string"
      ],
      "connectionsToLower": [
        {
          "id": "string",
          "ruleId": "string",
          "typeId": "string",
          "type": "string",
          "targetId": "string",
          "targetTypeId": "string",
          "targetName": "string",
          "targetColor": "string",
          "description": "string"
        }
      ],
      "connectionsToUpper": [
        {
          "id": "string",
          "ruleId": "string",
          "typeId": "string",
          "type": "string",
          "targetId": "string",
          "targetTypeId": "string",
          "targetName": "string",
          "targetColor": "string",
          "description": "string"
        }
      ]
    }
  ],
  "totalItems": 0
}
```

<h3 id="get__rest_configurationitems_full-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_full-responseschema">Response Schema</h3>

Status Code **200**

*Returns a portion of the whole number of configuration items with connections.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» items|[allOf]|false|none|Array with connection objects belonging to the given item|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|any|false|none|A configuration item object|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[id](#schemaid)|false|none|none|
|»»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»»» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»»»» name|string|true|none|Name of the configuration item, unique for each item type|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»»» attributes|[object]|false|none|Attributes of the item|
|»»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»»»» links|[object]|false|none|Links to external websites for the item|
|»»»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»»»» description|string|false|none|Description for the uri|
|»»»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|object|false|none|none|
|»»» connectionsToLower|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|
|»»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»»» ruleId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» type|string|false|none|Name of the connection type in the target's direction, i.e. forward for connections to lower and reverse for connections to upper.|
|»»»» targetId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»»» targetTypeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» targetName|string|false|none|Name of the target configuration item.|
|»»»» targetColor|[color](#schemacolor)(color code)|false|none|Color code of an item type|
|»»»» description|string|true|none|Connection description, must match the validation expression of the rule.|
|»»» connectionsToUpper|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» totalItems|integer|false|none|Number of all items to be found. If it is greater than the count of the items array, then more pages can be retrieved.|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_configurationitems_search

> Code samples

`POST /rest/configurationitems/search`

*performs a search for configuration items in the database and returns a list with results.*

> Body parameter

```json
{
  "nameOrValue": "string",
  "itemTypeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "connectionsToUpper": [
    {
      "connectionTypeId": "string",
      "itemTypeId": "string",
      "count": "0"
    }
  ],
  "connectionsToLower": [
    {
      "connectionTypeId": "string",
      "itemTypeId": "string",
      "count": "0"
    }
  ],
  "changedAfter": "2019-08-24",
  "changedBefore": "2019-08-24",
  "responsibleUser": "string"
}
```

<h3 id="post__rest_configurationitems_search-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[searchContent](#schemasearchcontent)|true|Search criteria to filter the list|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ]
  }
]
```

<h3 id="post__rest_configurationitems_search-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="post__rest_configurationitems_search-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items that match all of the given criteria.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items that match all of the given criteria.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»» name|string|true|none|Name of the configuration item, unique for each item type|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» attributes|[object]|false|none|Attributes of the item|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»» links|[object]|false|none|Links to external websites for the item|
|»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»» description|string|false|none|Description for the uri|
|»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_configurationitems_full_search

> Code samples

`POST /rest/configurationitems/full/search`

*performs a search for configuration items in the database and returns a list with results, including the connections.*

> Body parameter

```json
{
  "nameOrValue": "string",
  "itemTypeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "connectionsToUpper": [
    {
      "connectionTypeId": "string",
      "itemTypeId": "string",
      "count": "0"
    }
  ],
  "connectionsToLower": [
    {
      "connectionTypeId": "string",
      "itemTypeId": "string",
      "count": "0"
    }
  ],
  "changedAfter": "2019-08-24",
  "changedBefore": "2019-08-24",
  "responsibleUser": "string"
}
```

<h3 id="post__rest_configurationitems_full_search-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[searchContent](#schemasearchcontent)|true|Search criteria to filter the list|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ],
    "connectionsToLower": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "type": "string",
        "targetId": "string",
        "targetTypeId": "string",
        "targetName": "string",
        "targetColor": "string",
        "description": "string"
      }
    ],
    "connectionsToUpper": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "type": "string",
        "targetId": "string",
        "targetTypeId": "string",
        "targetName": "string",
        "targetColor": "string",
        "description": "string"
      }
    ]
  }
]
```

<h3 id="post__rest_configurationitems_full_search-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="post__rest_configurationitems_full_search-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items with connections, that match all of the given criteria.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items with connections, that match all of the given criteria.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|any|false|none|A configuration item object|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»»» name|string|true|none|Name of the configuration item, unique for each item type|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» attributes|[object]|false|none|Attributes of the item|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»»» links|[object]|false|none|Links to external websites for the item|
|»»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»»» description|string|false|none|Description for the uri|
|»»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|
|»» connectionsToLower|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» ruleId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» type|string|false|none|Name of the connection type in the target's direction, i.e. forward for connections to lower and reverse for connections to upper.|
|»»» targetId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» targetTypeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» targetName|string|false|none|Name of the target configuration item.|
|»»» targetColor|[color](#schemacolor)(color code)|false|none|Color code of an item type|
|»»» description|string|true|none|Connection description, must match the validation expression of the rule.|
|»» connectionsToUpper|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitems_{idList}

> Code samples

`GET /rest/configurationitems/{idList}`

*Get all configurations items with the given ids.*

<h3 id="get__rest_configurationitems_{idlist}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|idList|path|string|true|Single mongo id or comma separated list of ids.|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ]
  }
]
```

<h3 id="get__rest_configurationitems_{idlist}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_{idlist}-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items that have one of the given ids. If an id cannot be found, no error is thrown.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items that have one of the given ids. If an id cannot be found, no error is thrown.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»» name|string|true|none|Name of the configuration item, unique for each item type|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» attributes|[object]|false|none|Attributes of the item|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»» links|[object]|false|none|Links to external websites for the item|
|»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»» description|string|false|none|Description for the uri|
|»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitems_{idList}_full

> Code samples

`GET /rest/configurationitems/{idList}/full`

*Get all configurations items with their connections with the given ids.*

<h3 id="get__rest_configurationitems_{idlist}_full-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|idList|path|string|true|Single mongo id or comma separated list of ids.|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ],
    "connectionsToLower": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "type": "string",
        "targetId": "string",
        "targetTypeId": "string",
        "targetName": "string",
        "targetColor": "string",
        "description": "string"
      }
    ],
    "connectionsToUpper": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "type": "string",
        "targetId": "string",
        "targetTypeId": "string",
        "targetName": "string",
        "targetColor": "string",
        "description": "string"
      }
    ]
  }
]
```

<h3 id="get__rest_configurationitems_{idlist}_full-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_{idlist}_full-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items with connections, that have one of the given ids. If an id cannot be found, no error is thrown..*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items with connections, that have one of the given ids. If an id cannot be found, no error is thrown..|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|any|false|none|A configuration item object|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»»» name|string|true|none|Name of the configuration item, unique for each item type|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» attributes|[object]|false|none|Attributes of the item|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»»» links|[object]|false|none|Links to external websites for the item|
|»»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»»» description|string|false|none|Description for the uri|
|»»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|
|»» connectionsToLower|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» ruleId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» type|string|false|none|Name of the connection type in the target's direction, i.e. forward for connections to lower and reverse for connections to upper.|
|»»» targetId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» targetTypeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» targetName|string|false|none|Name of the target configuration item.|
|»»» targetColor|[color](#schemacolor)(color code)|false|none|Color code of an item type|
|»»» description|string|true|none|Connection description, must match the validation expression of the rule.|
|»» connectionsToUpper|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitems_byTypes_{idList}

> Code samples

`GET /rest/configurationitems/byTypes/{idList}`

*Get all configurations items that belong to the given type(s).*

<h3 id="get__rest_configurationitems_bytypes_{idlist}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|idList|path|string|true|Single mongo id or comma separated list of ids.|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ]
  }
]
```

<h3 id="get__rest_configurationitems_bytypes_{idlist}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_bytypes_{idlist}-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items that belong to the given item type.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items that belong to the given item type.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»» name|string|true|none|Name of the configuration item, unique for each item type|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» attributes|[object]|false|none|Attributes of the item|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»» links|[object]|false|none|Links to external websites for the item|
|»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»» description|string|false|none|Description for the uri|
|»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitems_byTypes_{idList}_full

> Code samples

`GET /rest/configurationitems/byTypes/{idList}/full`

*Get all configurations items with their connections, that belong to the given type(s).*

<h3 id="get__rest_configurationitems_bytypes_{idlist}_full-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|idList|path|string|true|Single mongo id or comma separated list of ids.|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ],
    "connectionsToLower": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "type": "string",
        "targetId": "string",
        "targetTypeId": "string",
        "targetName": "string",
        "targetColor": "string",
        "description": "string"
      }
    ],
    "connectionsToUpper": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "type": "string",
        "targetId": "string",
        "targetTypeId": "string",
        "targetName": "string",
        "targetColor": "string",
        "description": "string"
      }
    ]
  }
]
```

<h3 id="get__rest_configurationitems_bytypes_{idlist}_full-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_bytypes_{idlist}_full-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items with connections, that belong to the given item type.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items with connections, that belong to the given item type.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|any|false|none|A configuration item object|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»»» name|string|true|none|Name of the configuration item, unique for each item type|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» attributes|[object]|false|none|Attributes of the item|
|»»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»»» links|[object]|false|none|Links to external websites for the item|
|»»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»»» description|string|false|none|Description for the uri|
|»»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|
|»» connectionsToLower|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» ruleId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» type|string|false|none|Name of the connection type in the target's direction, i.e. forward for connections to lower and reverse for connections to upper.|
|»»» targetId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»»» targetTypeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» targetName|string|false|none|Name of the target configuration item.|
|»»» targetColor|[color](#schemacolor)(color code)|false|none|Color code of an item type|
|»»» description|string|true|none|Connection description, must match the validation expression of the rule.|
|»» connectionsToUpper|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitems_available_{ruleId}_{count}

> Code samples

`GET /rest/configurationitems/available/{ruleId}/{count}`

*Returns configuration items that are not connected due to the given rule or whose connections count plus the given count doesn't exceed the allowed range.*

<h3 id="get__rest_configurationitems_available_{ruleid}_{count}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ruleId|path|[mongoid](#schemamongoid)|true|Id of the connection rule|
|count|path|integer|true|Number of items to be connected to.|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ]
  }
]
```

<h3 id="get__rest_configurationitems_available_{ruleid}_{count}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_available_{ruleid}_{count}-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items that match the given criteria.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items that match the given criteria.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»» name|string|true|none|Name of the configuration item, unique for each item type|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» attributes|[object]|false|none|Attributes of the item|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»» links|[object]|false|none|Links to external websites for the item|
|»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»» description|string|false|none|Description for the uri|
|»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitems_connectableAsLowerItem_rule_{ruleId}

> Code samples

`GET /rest/configurationitems/connectableAsLowerItem/rule/{ruleId}`

*Returns configuration items that are connectable as lower item for the given rule.*

That means, they are of the appropriate type and do have at least one free connection.

<h3 id="get__rest_configurationitems_connectableasloweritem_rule_{ruleid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ruleId|path|[mongoid](#schemamongoid)|true|Id of the connection rule|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ]
  }
]
```

<h3 id="get__rest_configurationitems_connectableasloweritem_rule_{ruleid}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_connectableasloweritem_rule_{ruleid}-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items that match the given criteria.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items that match the given criteria.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»» name|string|true|none|Name of the configuration item, unique for each item type|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» attributes|[object]|false|none|Attributes of the item|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»» links|[object]|false|none|Links to external websites for the item|
|»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»» description|string|false|none|Description for the uri|
|»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitems_connectableAsLowerItem_{id}_rule_{ruleId}

> Code samples

`GET /rest/configurationitems/connectableAsLowerItem/{id}/rule/{ruleId}`

*Returns configuration items that are connectable as lower item for the given configuration item and rule.*

That means, they are of the appropriate type, do have at least one free connection and are not already connected to the current item.

<h3 id="get__rest_configurationitems_connectableasloweritem_{id}_rule_{ruleid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|
|ruleId|path|[mongoid](#schemamongoid)|true|Id of the connection rule|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ]
  }
]
```

<h3 id="get__rest_configurationitems_connectableasloweritem_{id}_rule_{ruleid}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_connectableasloweritem_{id}_rule_{ruleid}-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items that match the given criteria.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items that match the given criteria.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»» name|string|true|none|Name of the configuration item, unique for each item type|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» attributes|[object]|false|none|Attributes of the item|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»» links|[object]|false|none|Links to external websites for the item|
|»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»» description|string|false|none|Description for the uri|
|»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_configurationitems_connectableAsUpperItem_{id}_rule_{ruleId}

> Code samples

`GET /rest/configurationitems/connectableAsUpperItem/{id}/rule/{ruleId}`

*Returns configuration items that are connectable as upper item for the given configuration item and rule.*

That means, they are of the appropriate type, do have at least one free connection and are not already connected to the current item.

<h3 id="get__rest_configurationitems_connectableasupperitem_{id}_rule_{ruleid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|
|ruleId|path|[mongoid](#schemamongoid)|true|Id of the connection rule|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ]
  }
]
```

<h3 id="get__rest_configurationitems_connectableasupperitem_{id}_rule_{ruleid}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_configurationitems_connectableasupperitem_{id}_rule_{ruleid}-responseschema">Response Schema</h3>

Status Code **200**

*List of configuration items that match the given criteria.*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|List of configuration items that match the given criteria.|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[id](#schemaid)|false|none|none|
|»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|
|»» name|string|true|none|Name of the configuration item, unique for each item type|
|»» typeId|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|
|»» attributes|[object]|false|none|Attributes of the item|
|»»» typeId|[mongoid](#schemamongoid)(mongo id)|false|none|Unique id|
|»»» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|»» links|[object]|false|none|Links to external websites for the item|
|»»» uri|string(url)|false|none|Url of the link, must be http or https|
|»»» description|string|false|none|Description for the uri|
|»» users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_connection

> Code samples

`POST /rest/connection`

*Create a new connection*

> Body parameter

```json
{
  "typeId": {
    "id": "string"
  },
  "ruleId": {
    "id": "string"
  },
  "upperItem": {
    "id": "string"
  },
  "lowerItem": {
    "id": "string"
  },
  "description": "string"
}
```

<h3 id="post__rest_connection-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[connectionBasic](#schemaconnectionbasic)|true|Data for the new connection|

> Example responses

> 201 Response

```json
{
  "id": "string",
  "typeId": {
    "id": "string"
  },
  "ruleId": {
    "id": "string"
  },
  "upperItem": {
    "id": "string"
  },
  "lowerItem": {
    "id": "string"
  },
  "description": "string"
}
```

<h3 id="post__rest_connection-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[connection](#schemaconnection)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connection_{id}

> Code samples

`GET /rest/connection/{id}`

*Get a single connection by id*

<h3 id="get__rest_connection_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "typeId": {
    "id": "string"
  },
  "ruleId": {
    "id": "string"
  },
  "upperItem": {
    "id": "string"
  },
  "lowerItem": {
    "id": "string"
  },
  "description": "string"
}
```

<h3 id="get__rest_connection_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connection](#schemaconnection)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## delete__rest_connection_{id}

> Code samples

`DELETE /rest/connection/{id}`

*Delete the connection*

<h3 id="delete__rest_connection_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "typeId": {
    "id": "string"
  },
  "ruleId": {
    "id": "string"
  },
  "upperItem": {
    "id": "string"
  },
  "lowerItem": {
    "id": "string"
  },
  "description": "string"
}
```

<h3 id="delete__rest_connection_{id}-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connection](#schemaconnection)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_connection_{id}_description

> Code samples

`PUT /rest/connection/{id}/description`

*Update the connection description*

> Body parameter

```json
{
  "description": "string"
}
```

<h3 id="put__rest_connection_{id}_description-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|[mongoid](#schemamongoid)|true|Id of the object|
|body|body|[connectionDescription](#schemaconnectiondescription)|true|Updated connection description|

> Example responses

> 200 Response

```json
{
  "id": "string",
  "typeId": {
    "id": "string"
  },
  "ruleId": {
    "id": "string"
  },
  "upperItem": {
    "id": "string"
  },
  "lowerItem": {
    "id": "string"
  },
  "description": "string"
}
```

<h3 id="put__rest_connection_{id}_description-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[connection](#schemaconnection)|
|304|[Not Modified](https://tools.ietf.org/html/rfc7232#section-4.1)|nothing changed|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connections

> Code samples

`GET /rest/connections`

*Return a portion of the whole number of connection objects as an array*

> Example responses

> 200 Response

```json
{
  "connections": [
    {
      "id": "string",
      "typeId": {
        "id": "string"
      },
      "ruleId": {
        "id": "string"
      },
      "upperItem": {
        "id": "string"
      },
      "lowerItem": {
        "id": "string"
      },
      "description": "string"
    }
  ],
  "totalConnections": 0
}
```

<h3 id="get__rest_connections-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="get__rest_connections-responseschema">Response Schema</h3>

Status Code **200**

*Object with connections*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» connections|[allOf]|true|none|Array of connection objects|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[id](#schemaid)|false|none|none|
|»»» id|[mongoid](#schemamongoid)(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|»» *anonymous*|[connectionBasic](#schemaconnectionbasic)|false|none|A connection object for creating, linking two configuration items together in a hierarchy|
|»»» typeId|[id](#schemaid)|true|none|none|
|»»» ruleId|[id](#schemaid)|true|none|none|
|»»» upperItem|[id](#schemaid)|true|none|none|
|»»» lowerItem|[id](#schemaid)|true|none|none|
|»»» description|string|true|none|Description of the connection, must match the validation expression of the connection rule.|

*continued*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» totalConnections|number|true|none|Total number of connections in database|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## post__rest_import_convertFileToTable

> Code samples

`POST /rest/import/convertFileToTable`

*Uploads an XLSX or CSV file and converts it into a JSON structure*

> Body parameter

```yaml
workbook: string

```

<h3 id="post__rest_import_convertfiletotable-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|true|XLSX or CSV file with a workbook name|
|» workbook|body|string(binary)|false|none|

> Example responses

> 200 Response

```json
{
  "fileName": "string",
  "fileType": "string",
  "sheets": [
    {
      "name": "string",
      "lines": [
        [
          "string"
        ]
      ]
    }
  ]
}
```

<h3 id="post__rest_import_convertfiletotable-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|object not found|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="post__rest_import_convertfiletotable-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» fileName|string(filename)|false|none|none|
|» fileType|string(filename)|false|none|none|
|» sheets|[object]|false|none|none|
|»» name|string(filename)|false|none|none|
|»» lines|[array]|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## put__rest_import_dataTable

> Code samples

`PUT /rest/import/dataTable`

*Imports objects from a table of data*

> Body parameter

```json
{
  "itemTypeId": "string",
  "columns": [
    {
      "targetType": "name",
      "targetId": "string"
    }
  ],
  "rows": [
    [
      "string"
    ]
  ]
}
```

<h3 id="put__rest_import_datatable-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|true|A table that has the column descriptions and cells with data|
|» itemTypeId|body|[mongoid](#schemamongoid)(mongo id)|true|Unique id|
|» columns|body|[object]|true|none|
|»» targetType|body|string|true|Type of the column to be imported|
|»» targetId|body|[mongoid](#schemamongoid)(mongo id)|false|Unique id|
|» rows|body|[array]|true|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|»» targetType|name|
|»» targetType|attribute|
|»» targetType|connection to upper|
|»» targetType|connection to lower|
|»» targetType|linkdescription|
|»» targetType|linkaddress|

> Example responses

> 200 Response

```json
[
  {
    "index": 1,
    "message": "string",
    "subject": "string",
    "details": "string",
    "severity": 0
  }
]
```

<h3 id="put__rest_import_datatable-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|invalid username or password|[error](#schemaerror)|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|unsupported media type|string|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|Validation errors occured|[validationError](#schemavalidationerror)|
|default|Default|Server error|[error](#schemaerror)|

<h3 id="put__rest_import_datatable-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» index|integer(int64)|false|none|Line number|
|» message|string|false|none|Result of the action that was performed|
|» subject|string|false|none|Object that was used|
|» details|string|false|none|More information about the action|
|» severity|integer|false|none|Severity of the message: 0 = info, 1 = warning, 2 = error (line could not be imported completely), 3 = fatal (stopped import)|

#### Enumerated Values

|Property|Value|
|---|---|
|severity|0|
|severity|1|
|severity|2|
|severity|3|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

# Schemas

<h2 id="tocS_error">error</h2>
<!-- backwards compatibility -->
<a id="schemaerror"></a>
<a id="schema_error"></a>
<a id="tocSerror"></a>
<a id="tocserror"></a>

```json
{
  "message": "string"
}

```

An error object with a message

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|message|string|false|none|Main error message|

<h2 id="tocS_validationError">validationError</h2>
<!-- backwards compatibility -->
<a id="schemavalidationerror"></a>
<a id="schema_validationError"></a>
<a id="tocSvalidationerror"></a>
<a id="tocsvalidationerror"></a>

```json
{
  "message": "string",
  "data": {
    "errors": [
      {
        "value": "string",
        "msg": "string",
        "param": "string",
        "location": "body"
      }
    ]
  }
}

```

An error object that enumerates all validation errors

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|message|string|false|none|Main error message|
|data|object|false|none|Detailed errors|
|» errors|[object]|false|none|none|
|»» value|string|false|none|Problematic value that was sent|
|»» msg|string|false|none|Validation error message|
|»» param|string|false|none|Parameter name with validation problem|
|»» location|string|false|none|Location of the parameter|

#### Enumerated Values

|Property|Value|
|---|---|
|location|body|
|location|path|
|location|params|

<h2 id="tocS_mongoid">mongoid</h2>
<!-- backwards compatibility -->
<a id="schemamongoid"></a>
<a id="schema_mongoid"></a>
<a id="tocSmongoid"></a>
<a id="tocsmongoid"></a>

```json
"string"

```

Unique id

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string(mongo id)|false|none|Unique id|

<h2 id="tocS_id">id</h2>
<!-- backwards compatibility -->
<a id="schemaid"></a>
<a id="schema_id"></a>
<a id="tocSid"></a>
<a id="tocsid"></a>

```json
{
  "id": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|[mongoid](#schemamongoid)|true|none|Unique id|

<h2 id="tocS_color">color</h2>
<!-- backwards compatibility -->
<a id="schemacolor"></a>
<a id="schema_color"></a>
<a id="tocScolor"></a>
<a id="tocscolor"></a>

```json
"string"

```

Color code of an item type

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string(color code)|false|none|Color code of an item type|

<h2 id="tocS_date">date</h2>
<!-- backwards compatibility -->
<a id="schemadate"></a>
<a id="schema_date"></a>
<a id="tocSdate"></a>
<a id="tocsdate"></a>

```json
"2019-08-24"

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string(date)|false|none|none|

<h2 id="tocS_attributeGroupBasic">attributeGroupBasic</h2>
<!-- backwards compatibility -->
<a id="schemaattributegroupbasic"></a>
<a id="schema_attributeGroupBasic"></a>
<a id="tocSattributegroupbasic"></a>
<a id="tocsattributegroupbasic"></a>

```json
{
  "name": "string"
}

```

An attribute group object that handles multiple attribute types, without id, for creating.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|Unique name of the attribute group|

<h2 id="tocS_attributeGroup">attributeGroup</h2>
<!-- backwards compatibility -->
<a id="schemaattributegroup"></a>
<a id="schema_attributeGroup"></a>
<a id="tocSattributegroup"></a>
<a id="tocsattributegroup"></a>

```json
{
  "id": "string",
  "name": "string"
}

```

An attribute group object that handles multiple attribute types.

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[id](#schemaid)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|

<h2 id="tocS_attributeTypeBasic">attributeTypeBasic</h2>
<!-- backwards compatibility -->
<a id="schemaattributetypebasic"></a>
<a id="schema_attributeTypeBasic"></a>
<a id="tocSattributetypebasic"></a>
<a id="tocsattributetypebasic"></a>

```json
{
  "name": "string",
  "attributeGroupId": "string",
  "validationExpression": "string"
}

```

An attribute type object for creating.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|Unique name of the attribute type|
|attributeGroupId|[mongoid](#schemamongoid)|true|none|id of the attribute group to which the attribute type belongs|
|validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<h2 id="tocS_attributeType">attributeType</h2>
<!-- backwards compatibility -->
<a id="schemaattributetype"></a>
<a id="schema_attributeType"></a>
<a id="tocSattributetype"></a>
<a id="tocsattributetype"></a>

```json
{
  "id": "string",
  "name": "string",
  "attributeGroupId": "string",
  "validationExpression": "string",
  "attributeGroupName": "string"
}

```

An attribute type object.

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[id](#schemaid)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|
|» attributeGroupName|string|false|none|name of the attribute group to which the attribute type belongs|

<h2 id="tocS_attributeTypeToItemTypePayload">attributeTypeToItemTypePayload</h2>
<!-- backwards compatibility -->
<a id="schemaattributetypetoitemtypepayload"></a>
<a id="schema_attributeTypeToItemTypePayload"></a>
<a id="tocSattributetypetoitemtypepayload"></a>
<a id="tocsattributetypetoitemtypepayload"></a>

```json
{
  "newItemTypeName": "string",
  "backColor": "string",
  "connectionTypeId": "string",
  "position": "above",
  "attributeTypesToTransfer": [
    {
      "id": "string"
    }
  ]
}

```

Data needed for migrating an attribute type into an item type

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|newItemTypeName|string|false|none|Name of the new item type. If it is not set, the name of the attribute type will be used instead.|
|backColor|[color](#schemacolor)|true|none|Background color of the new item type.|
|connectionTypeId|[mongoid](#schemamongoid)|true|none|Id of the connections type to use when creating new connection rules.|
|position|string|true|none|The position of the new item in connections to the processed items|
|attributeTypesToTransfer|[[id](#schemaid)]|false|none|Ids of attributes types that will be transferred to the new item type while processing|

#### Enumerated Values

|Property|Value|
|---|---|
|position|above|
|position|below|

<h2 id="tocS_attributeTypeToItemTypeResult">attributeTypeToItemTypeResult</h2>
<!-- backwards compatibility -->
<a id="schemaattributetypetoitemtyperesult"></a>
<a id="schema_attributeTypeToItemTypeResult"></a>
<a id="tocSattributetypetoitemtyperesult"></a>
<a id="tocsattributetypetoitemtyperesult"></a>

```json
{
  "itemType": {
    "id": "string",
    "name": "string",
    "backColor": "string",
    "attributeGroups": [
      {
        "id": "string",
        "name": "string"
      }
    ]
  },
  "items": [
    {
      "id": "string",
      "name": "string",
      "typeId": "string",
      "attributes": [
        {
          "typeId": "string",
          "value": "string"
        }
      ],
      "links": [
        {
          "uri": "string",
          "description": "string"
        }
      ],
      "users": [
        "string"
      ]
    }
  ],
  "connections": [
    {
      "id": "string",
      "typeId": {
        "id": "string"
      },
      "ruleId": {
        "id": "string"
      },
      "upperItem": {
        "id": "string"
      },
      "lowerItem": {
        "id": "string"
      },
      "description": "string"
    }
  ],
  "deletedAttributeType": {
    "id": "string",
    "name": "string",
    "attributeGroupId": "string",
    "validationExpression": "string",
    "attributeGroupName": "string"
  }
}

```

Results of processing the migration

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|itemType|[itemType](#schemaitemtype)|false|none|Item type that was created or used in process|
|items|[[configurationItem](#schemaconfigurationitem)]|false|none|Items that were changed in process|
|connections|[[connection](#schemaconnection)]|false|none|Connections that were created while processing request|
|deletedAttributeType|[attributeType](#schemaattributetype)|false|none|Attribute type that was deleted at the end of the process|

<h2 id="tocS_connectionTypeBasic">connectionTypeBasic</h2>
<!-- backwards compatibility -->
<a id="schemaconnectiontypebasic"></a>
<a id="schema_connectionTypeBasic"></a>
<a id="tocSconnectiontypebasic"></a>
<a id="tocsconnectiontypebasic"></a>

```json
{
  "name": "string",
  "reverseName": "string"
}

```

A connection type object for creating.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|Unique name of the connection type when viewing from the upper item|
|reverseName|string|true|none|Name of the connection type when viewing from the lower item|

<h2 id="tocS_connectionType">connectionType</h2>
<!-- backwards compatibility -->
<a id="schemaconnectiontype"></a>
<a id="schema_connectionType"></a>
<a id="tocSconnectiontype"></a>
<a id="tocsconnectiontype"></a>

```json
{
  "id": "string",
  "name": "string",
  "reverseName": "string"
}

```

A connection type object.

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[id](#schemaid)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[connectionTypeBasic](#schemaconnectiontypebasic)|false|none|A connection type object for creating.|

<h2 id="tocS_itemTypeBasic">itemTypeBasic</h2>
<!-- backwards compatibility -->
<a id="schemaitemtypebasic"></a>
<a id="schema_itemTypeBasic"></a>
<a id="tocSitemtypebasic"></a>
<a id="tocsitemtypebasic"></a>

```json
{
  "name": "string",
  "backColor": "string",
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}

```

An item type object for creation.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|Unique name of the item type|
|backColor|[color](#schemacolor)|true|none|Color code of an item type|
|attributeGroups|[[attributeGroup](#schemaattributegroup)]|false|none|Attribute groups that are mapped to the item type|

<h2 id="tocS_itemType">itemType</h2>
<!-- backwards compatibility -->
<a id="schemaitemtype"></a>
<a id="schema_itemType"></a>
<a id="tocSitemtype"></a>
<a id="tocsitemtype"></a>

```json
{
  "id": "string",
  "name": "string",
  "backColor": "string",
  "attributeGroups": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}

```

An item type object.

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[id](#schemaid)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|

<h2 id="tocS_connectionRuleBasic">connectionRuleBasic</h2>
<!-- backwards compatibility -->
<a id="schemaconnectionrulebasic"></a>
<a id="schema_connectionRuleBasic"></a>
<a id="tocSconnectionrulebasic"></a>
<a id="tocsconnectionrulebasic"></a>

```json
{
  "upperItemTypeId": "string",
  "connectionTypeId": "string",
  "lowerItemTypeId": "string",
  "maxConnectionsToUpper": 1,
  "maxConnectionsToLower": 1,
  "validationExpression": "string"
}

```

A connection rule object for creating. It allows connections between items of two different types.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|upperItemTypeId|[mongoid](#schemamongoid)|true|none|Unique id of the item type in the upper position|
|connectionTypeId|[mongoid](#schemamongoid)|true|none|Unique id of the connection type|
|lowerItemTypeId|[mongoid](#schemamongoid)|true|none|Unique id of the item type in the lower position|
|maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<h2 id="tocS_connectionRule">connectionRule</h2>
<!-- backwards compatibility -->
<a id="schemaconnectionrule"></a>
<a id="schema_connectionRule"></a>
<a id="tocSconnectionrule"></a>
<a id="tocsconnectionrule"></a>

```json
{
  "id": "string",
  "upperItemTypeId": "string",
  "connectionTypeId": "string",
  "lowerItemTypeId": "string",
  "maxConnectionsToUpper": 1,
  "maxConnectionsToLower": 1,
  "validationExpression": "string"
}

```

A connection rule object. It allows connections between items of two different types.

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[id](#schemaid)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|

<h2 id="tocS_userInfo">userInfo</h2>
<!-- backwards compatibility -->
<a id="schemauserinfo"></a>
<a id="schema_userInfo"></a>
<a id="tocSuserinfo"></a>
<a id="tocsuserinfo"></a>

```json
{
  "accountName": "string",
  "role": 0,
  "roleName": "Reader"
}

```

Object with data about a user

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|accountName|string|true|none|Account name of the user|
|role|number|true|none|User role: 0 - Reader, 1 - Editor, 2 - Administrator|
|roleName|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|role|0|
|role|1|
|role|2|
|roleName|Reader|
|roleName|Editor|
|roleName|Administrator|

<h2 id="tocS_credential">credential</h2>
<!-- backwards compatibility -->
<a id="schemacredential"></a>
<a id="schema_credential"></a>
<a id="tocScredential"></a>
<a id="tocscredential"></a>

```json
{
  "accountName": "string",
  "role": 0,
  "passphrase": "string"
}

```

Object with user credentials

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|accountName|string|true|none|Account name of the user|
|role|number|true|none|User role: 0 - Reader, 1 - Editor, 2 - Administrator|
|passphrase|string(complex password)|false|none|(Only required for JWT): Passphrase for the user|

#### Enumerated Values

|Property|Value|
|---|---|
|role|0|
|role|1|
|role|2|

<h2 id="tocS_configurationItemBasic">configurationItemBasic</h2>
<!-- backwards compatibility -->
<a id="schemaconfigurationitembasic"></a>
<a id="schema_configurationItemBasic"></a>
<a id="tocSconfigurationitembasic"></a>
<a id="tocsconfigurationitembasic"></a>

```json
{
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}

```

A configuration item object for creating.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|true|none|Name of the configuration item, unique for each item type|
|typeId|[mongoid](#schemamongoid)|true|none|Id of the item type|
|attributes|[object]|false|none|Attributes of the item|
|» typeId|[mongoid](#schemamongoid)|false|none|Id of the attribute type, must be allowd by the item type|
|» value|string|false|none|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|links|[object]|false|none|Links to external websites for the item|
|» uri|string(url)|false|none|Url of the link, must be http or https|
|» description|string|false|none|Description for the uri|
|users|[string]|false|none|List of the users that are responsible for the item, i.e. are able to change it|

<h2 id="tocS_configurationItem">configurationItem</h2>
<!-- backwards compatibility -->
<a id="schemaconfigurationitem"></a>
<a id="schema_configurationItem"></a>
<a id="tocSconfigurationitem"></a>
<a id="tocsconfigurationitem"></a>

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ]
}

```

A configuration item object

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[id](#schemaid)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[configurationItemBasic](#schemaconfigurationitembasic)|false|none|A configuration item object for creating.|

<h2 id="tocS_fullConnection">fullConnection</h2>
<!-- backwards compatibility -->
<a id="schemafullconnection"></a>
<a id="schema_fullConnection"></a>
<a id="tocSfullconnection"></a>
<a id="tocsfullconnection"></a>

```json
{
  "id": "string",
  "ruleId": "string",
  "typeId": "string",
  "type": "string",
  "targetId": "string",
  "targetTypeId": "string",
  "targetName": "string",
  "targetColor": "string",
  "description": "string"
}

```

transformed connection object for full configuration items

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|[mongoid](#schemamongoid)|true|none|Id of the connection.|
|ruleId|[mongoid](#schemamongoid)|true|none|Id of the connection rule. Rule must contain given item type as target (upper or lower) item type.|
|typeId|[mongoid](#schemamongoid)|false|none|Id of the connection type. If set, it must be equal to the connection type of the rule.|
|type|string|false|none|Name of the connection type in the target's direction, i.e. forward for connections to lower and reverse for connections to upper.|
|targetId|[mongoid](#schemamongoid)|true|none|Id of the configuration item to connect. Type of the target item must comply to target item type in connection rule.|
|targetTypeId|[mongoid](#schemamongoid)|false|none|Id of the item type of the connection rule.|
|targetName|string|false|none|Name of the target configuration item.|
|targetColor|[color](#schemacolor)|false|none|Color code of the target item type|
|description|string|true|none|Connection description, must match the validation expression of the rule.|

<h2 id="tocS_fullConfigurationItem">fullConfigurationItem</h2>
<!-- backwards compatibility -->
<a id="schemafullconfigurationitem"></a>
<a id="schema_fullConfigurationItem"></a>
<a id="tocSfullconfigurationitem"></a>
<a id="tocsfullconfigurationitem"></a>

```json
{
  "id": "string",
  "name": "string",
  "typeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "links": [
    {
      "uri": "string",
      "description": "string"
    }
  ],
  "users": [
    "string"
  ],
  "connectionsToLower": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "type": "string",
      "targetId": "string",
      "targetTypeId": "string",
      "targetName": "string",
      "targetColor": "string",
      "description": "string"
    }
  ],
  "connectionsToUpper": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "type": "string",
      "targetId": "string",
      "targetTypeId": "string",
      "targetName": "string",
      "targetColor": "string",
      "description": "string"
    }
  ]
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[configurationItem](#schemaconfigurationitem)|false|none|A configuration item object|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|
|» connectionsToLower|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|
|» connectionsToUpper|[[fullConnection](#schemafullconnection)]|false|none|Array of full connections|

<h2 id="tocS_connectionBasic">connectionBasic</h2>
<!-- backwards compatibility -->
<a id="schemaconnectionbasic"></a>
<a id="schema_connectionBasic"></a>
<a id="tocSconnectionbasic"></a>
<a id="tocsconnectionbasic"></a>

```json
{
  "typeId": {
    "id": "string"
  },
  "ruleId": {
    "id": "string"
  },
  "upperItem": {
    "id": "string"
  },
  "lowerItem": {
    "id": "string"
  },
  "description": "string"
}

```

A connection object for creating, linking two configuration items together in a hierarchy

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|typeId|[id](#schemaid)|true|none|Id of the connection type.|
|ruleId|[id](#schemaid)|true|none|Id of the connection rule.|
|upperItem|[id](#schemaid)|true|none|Id of the configuration item in the upper position.|
|lowerItem|[id](#schemaid)|true|none|Id of the configuration item in the lower position.|
|description|string|true|none|Description of the connection, must match the validation expression of the connection rule.|

<h2 id="tocS_connection">connection</h2>
<!-- backwards compatibility -->
<a id="schemaconnection"></a>
<a id="schema_connection"></a>
<a id="tocSconnection"></a>
<a id="tocsconnection"></a>

```json
{
  "id": "string",
  "typeId": {
    "id": "string"
  },
  "ruleId": {
    "id": "string"
  },
  "upperItem": {
    "id": "string"
  },
  "lowerItem": {
    "id": "string"
  },
  "description": "string"
}

```

A connection object, linking two configuration items together in a hierarchy

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[id](#schemaid)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[connectionBasic](#schemaconnectionbasic)|false|none|A connection object for creating, linking two configuration items together in a hierarchy|

<h2 id="tocS_connectionDescription">connectionDescription</h2>
<!-- backwards compatibility -->
<a id="schemaconnectiondescription"></a>
<a id="schema_connectionDescription"></a>
<a id="tocSconnectiondescription"></a>
<a id="tocsconnectiondescription"></a>

```json
{
  "description": "string"
}

```

Description data

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|description|string|false|none|Update description|

<h2 id="tocS_neighborItem">neighborItem</h2>
<!-- backwards compatibility -->
<a id="schemaneighboritem"></a>
<a id="schema_neighborItem"></a>
<a id="tocSneighboritem"></a>
<a id="tocsneighboritem"></a>

```json
{
  "level": 0,
  "path": "string",
  "direction": -1,
  "id": {
    "id": "string"
  },
  "item": {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ]
  },
  "fullItem": {
    "id": "string",
    "name": "string",
    "typeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "links": [
      {
        "uri": "string",
        "description": "string"
      }
    ],
    "users": [
      "string"
    ],
    "connectionsToLower": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "type": "string",
        "targetId": "string",
        "targetTypeId": "string",
        "targetName": "string",
        "targetColor": "string",
        "description": "string"
      }
    ],
    "connectionsToUpper": [
      {
        "id": "string",
        "ruleId": "string",
        "typeId": "string",
        "type": "string",
        "targetId": "string",
        "targetTypeId": "string",
        "targetName": "string",
        "targetColor": "string",
        "description": "string"
      }
    ]
  }
}

```

A neighbor search result, containing a configuration item

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|level|integer|true|none|Levels apart from the origin item|
|path|string|true|none|Path from the origin item that leads to this item|
|direction|integer|true|none|Direction, in which the path was created. -1 = up, 0 = both, 1 = down|
|id|[id](#schemaid)|true|none|Id of the item.|
|item|[configurationItem](#schemaconfigurationitem)|true|none|The item that was found.|
|fullItem|[fullConfigurationItem](#schemafullconfigurationitem)|true|none|The item that was found, together with all connections.|

#### Enumerated Values

|Property|Value|
|---|---|
|direction|-1|
|direction|0|
|direction|1|

<h2 id="tocS_itemHistory">itemHistory</h2>
<!-- backwards compatibility -->
<a id="schemaitemhistory"></a>
<a id="schema_itemHistory"></a>
<a id="tocSitemhistory"></a>
<a id="tocsitemhistory"></a>

```json
{
  "item": {
    "id": "string",
    "typeId": "string",
    "type": "string",
    "lastChange": "2019-08-24",
    "changedBy": "string",
    "deleted": true,
    "oldVersions": [
      {
        "name": "string",
        "type": "string",
        "changedAt": "2019-08-24",
        "attributes": [
          {
            "typeId": "string",
            "type": "string",
            "value": "string"
          }
        ],
        "links": [
          {
            "uri": "string",
            "description": "string"
          }
        ]
      }
    ]
  },
  "connectionsToLower": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "typeName": "string",
      "reverseName": "string",
      "upperItemId": "string",
      "lowerItemId": "string",
      "lastChange": "2019-08-24",
      "deleted": true,
      "descriptions": [
        "string"
      ]
    }
  ],
  "connectionsToUpper": [
    {
      "id": "string",
      "ruleId": "string",
      "typeId": "string",
      "typeName": "string",
      "reverseName": "string",
      "upperItemId": "string",
      "lowerItemId": "string",
      "lastChange": "2019-08-24",
      "descriptions": [
        "string"
      ]
    }
  ]
}

```

An object representing all historic states of a configuration item

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|item|object|false|none|none|
|» id|[mongoid](#schemamongoid)|false|none|Unique id of the item.|
|» typeId|[mongoid](#schemamongoid)|false|none|Id of the item type.|
|» type|string|false|none|Name of the item type.|
|» lastChange|[date](#schemadate)|false|none|Date and time when the item was last changed.|
|» changedBy|string|false|none|Account name of the changing person|
|» deleted|boolean|false|none|Whether the original item was deleted.|
|» oldVersions|[object]|false|none|Data objects with all old versions of the item.|
|»» name|string|false|none|Historic name of the item.|
|»» type|string|false|none|Historic type name of the item.|
|»» changedAt|[date](#schemadate)|false|none|Date, when the change to this version occured.|
|»» attributes|[object]|false|none|Array with attribute objects.|
|»»» typeId|[mongoid](#schemamongoid)|false|none|Id of the attribute type|
|»»» type|string|false|none|Historic type name of the attribute.|
|»»» value|string|false|none|Historic value of the attribute.|
|»» links|[object]|false|none|Array with hyperlinks.|
|»»» uri|string|false|none|Historic link address.|
|»»» description|string|false|none|Historic link description.|
|connectionsToLower|[object]|false|none|Array of objects with historic connections that belonged to the item as upper item.|
|» id|[mongoid](#schemamongoid)|false|none|Unique id of the connection.|
|» ruleId|[mongoid](#schemamongoid)|false|none|Id of the connection rule.|
|» typeId|[mongoid](#schemamongoid)|false|none|Id of the connection type.|
|» typeName|string|false|none|Historic name of the connection type.|
|» reverseName|string|false|none|Historic reverse name of the connection type for the reverse direction.|
|» upperItemId|[mongoid](#schemamongoid)|false|none|Id of the upper configuration item.|
|» lowerItemId|[mongoid](#schemamongoid)|false|none|Id of the lower configuration item.|
|» lastChange|[date](#schemadate)|false|none|Date, when the last change occured|
|» deleted|boolean|false|none|Whether the original connections was deleted|
|» descriptions|[string]|false|none|List of the historic descriptions of the connections, since only that can be changed.|
|connectionsToUpper|[object]|false|none|Array of objects with historic connections that belonged to the item as lower item.|
|» id|[mongoid](#schemamongoid)|false|none|Unique id of the connection.|
|» ruleId|[mongoid](#schemamongoid)|false|none|Id of the connection rule.|
|» typeId|[mongoid](#schemamongoid)|false|none|Id of the connection type.|
|» typeName|string|false|none|Historic name of the connection type.|
|» reverseName|string|false|none|Historic reverse name of the connection type for the reverse direction.|
|» upperItemId|[mongoid](#schemamongoid)|false|none|Id of the upper configuration item.|
|» lowerItemId|[mongoid](#schemamongoid)|false|none|Id of the lower configuration item.|
|» lastChange|[date](#schemadate)|false|none|Date, when the last change occured|
|» descriptions|[string]|false|none|List of the historic descriptions of the connections, since only that can be changed.|

<h2 id="tocS_searchContent">searchContent</h2>
<!-- backwards compatibility -->
<a id="schemasearchcontent"></a>
<a id="schema_searchContent"></a>
<a id="tocSsearchcontent"></a>
<a id="tocssearchcontent"></a>

```json
{
  "nameOrValue": "string",
  "itemTypeId": "string",
  "attributes": [
    {
      "typeId": "string",
      "value": "string"
    }
  ],
  "connectionsToUpper": [
    {
      "connectionTypeId": "string",
      "itemTypeId": "string",
      "count": "0"
    }
  ],
  "connectionsToLower": [
    {
      "connectionTypeId": "string",
      "itemTypeId": "string",
      "count": "0"
    }
  ],
  "changedAfter": "2019-08-24",
  "changedBefore": "2019-08-24",
  "responsibleUser": "string"
}

```

Search criteria. At least one of the properties nameOrValue, itemTypeId or attributes must be set.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|nameOrValue|string|false|none|Part of a configuration item name or attribute value to search for.|
|itemTypeId|[mongoid](#schemamongoid)|false|none|Id of an item type to be searched for. If this object is used inside a neighbor search, it must be identical to the other item type id.|
|attributes|[object]|false|none|Array of attribute types and values to search for.|
|» typeId|[mongoid](#schemamongoid)|true|none|Id of the attribute type to search for|
|» value|string|true|none|Value of the attribute type, if empty, search for non existent items, value can be negated with leading exclamation mark.|
|connectionsToUpper|[object]|false|none|Array of connection criteria to search for.|
|» connectionTypeId|[mongoid](#schemamongoid)|true|none|Id of the connection type, that a searched item must possess.|
|» itemTypeId|[mongoid](#schemamongoid)|false|none|Optional. Id of the item type, that the connection must have.|
|» count|string|true|none|Number of connections, that an item must possess. 0 = none, 1 = one, 1+ = at least one, 2+ = more than one.|
|connectionsToLower|[object]|false|none|Array of connection criteria to search for.|
|» connectionTypeId|[mongoid](#schemamongoid)|true|none|Id of the connection type, that a searched item must possess.|
|» itemTypeId|[mongoid](#schemamongoid)|false|none|Optional. Id of the item type, that the connection must have.|
|» count|string|true|none|Number of connections, that an item must possess. 0 = none, 1 = one, 1+ = at least one, 2+ = more than one.|
|changedAfter|[date](#schemadate)|false|none|A date, after that the item was changed.|
|changedBefore|[date](#schemadate)|false|none|A date, after which the item was not changed anymore.|
|responsibleUser|string|false|none|The account name of the user that must be part of the responsible users' list.|

#### Enumerated Values

|Property|Value|
|---|---|
|count|0|
|count|1|
|count|1+|
|count|2+|
|count|0|
|count|1|
|count|1+|
|count|2+|

<h2 id="tocS_neighborSearch">neighborSearch</h2>
<!-- backwards compatibility -->
<a id="schemaneighborsearch"></a>
<a id="schema_neighborSearch"></a>
<a id="tocSneighborsearch"></a>
<a id="tocsneighborsearch"></a>

```json
{
  "itemTypeId": "string",
  "maxLevels": 1,
  "searchDirection": "up",
  "extraSearch": {
    "nameOrValue": "string",
    "itemTypeId": "string",
    "attributes": [
      {
        "typeId": "string",
        "value": "string"
      }
    ],
    "connectionsToUpper": [
      {
        "connectionTypeId": "string",
        "itemTypeId": "string",
        "count": "0"
      }
    ],
    "connectionsToLower": [
      {
        "connectionTypeId": "string",
        "itemTypeId": "string",
        "count": "0"
      }
    ],
    "changedAfter": "2019-08-24",
    "changedBefore": "2019-08-24",
    "responsibleUser": "string"
  }
}

```

Search parameters

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|itemTypeId|[mongoid](#schemamongoid)|true|none|Id of the item type to search|
|maxLevels|integer|true|none|Maximum of levels to search|
|searchDirection|string|true|none|Direction for the search|
|extraSearch|[searchContent](#schemasearchcontent)|false|none|Extra filter conditions for the result|

#### Enumerated Values

|Property|Value|
|---|---|
|searchDirection|up|
|searchDirection|down|
|searchDirection|both|

