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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|
|itemTypeId|path|string(mongo id)|true|Id of an item type|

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
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributegroups_InItemType_{id}

> Code samples

`GET /rest/attributegroups/InItemType/{id}`

*Return all attribute group objects that belong to a given item type as an array*

<h3 id="get__rest_attributegroups_initemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeGroupBasic](#schemaattributegroupbasic)|false|none|An attribute group object that handles multiple attribute types, without id, for creating.|
|»» name|string|true|none|Unique name of the attribute group|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_attributegroups_NotInItemType_{id}

> Code samples

`GET /rest/attributegroups/NotInItemType/{id}`

*Return all attribute group objects that do not belong to the given item type as an array*

<h3 id="get__rest_attributegroups_notinitemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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

## get__rest_attributetype_{id}_candelete

> Code samples

`GET /rest/attributetype/{id}/candelete`

*Check, if the given attribute type can be deleted (i. e. is not used in any other context)*

<h3 id="get__rest_attributetype_{id}_candelete-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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

## get__rest_attributetype_{id}_ItemAttributes_Count

> Code samples

`GET /rest/attributetype/{id}/ItemAttributes/Count`

*Returns the number of existing attributes of the given attribute type*

<h3 id="get__rest_attributetype_{id}_itemattributes_count-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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

## get__rest_attributetype_{id}_CorrespondingValuesOfType

> Code samples

`GET /rest/attributetype/{id}/CorrespondingValuesOfType`

*Returns those attribute types whose values are coherent to the values of the given attribute type and can therefore be migrated together with the attribute type*

<h3 id="get__rest_attributetype_{id}_correspondingvaluesoftype-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»» name|string|true|none|Unique name of the attribute type|
|»» attributeGroupId|string(mongo id)|true|none|id of the attribute group to which the attribute type belongs|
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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»» name|string|true|none|Unique name of the attribute type|
|»» attributeGroupId|string(mongo id)|true|none|id of the attribute group to which the attribute type belongs|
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

## get__rest_attributetypes_ForGroup_{id}

> Code samples

`GET /rest/attributetypes/ForGroup/{id}`

*Return all attribute type objects that belong to the given attribute group as an array*

<h3 id="get__rest_attributetypes_forgroup_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»» name|string|true|none|Unique name of the attribute type|
|»» attributeGroupId|string(mongo id)|true|none|id of the attribute group to which the attribute type belongs|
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

## get__rest_attributetypes_ForItemType_{id}

> Code samples

`GET /rest/attributetypes/ForItemType/{id}`

*Return all attribute type objects that belong to the given item type as an array*

<h3 id="get__rest_attributetypes_foritemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[attributeTypeBasic](#schemaattributetypebasic)|false|none|An attribute type object for creating.|
|»» name|string|true|none|Unique name of the attribute type|
|»» attributeGroupId|string(mongo id)|true|none|id of the attribute group to which the attribute type belongs|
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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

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
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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

## get__rest_itemtypes_ForUpper_{id}_ConnectionType_{connectionType}

> Code samples

`GET /rest/itemtypes/ForUpper/{id}/ConnectionType/{connectionType}`

*Returns the lower item types, that are allowed to be connected to for a given upper item type and connection type, in an array*

<h3 id="get__rest_itemtypes_forupper_{id}_connectiontype_{connectiontype}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|
|connectionType|path|string(mongo id)|true|Id of the connection type|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|
|»» name|string|true|none|Unique name of the item type|
|»» backColor|string(color code)|true|none|Color code of the item type|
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

## get__rest_itemtypes_ForLower_{id}_ConnectionType_{connectionType}

> Code samples

`GET /rest/itemtypes/ForLower/{id}/ConnectionType/{connectionType}`

*Returns the uppwer item types, that are allowed to be connected to for a given lowper item type and connection type, in an array*

<h3 id="get__rest_itemtypes_forlower_{id}_connectiontype_{connectiontype}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|
|connectionType|path|string(mongo id)|true|Id of the connection type|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|
|»» name|string|true|none|Unique name of the item type|
|»» backColor|string(color code)|true|none|Color code of the item type|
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

## get__rest_itemtypes_ByAllowedAttributeType_{id}

> Code samples

`GET /rest/itemtypes/ByAllowedAttributeType/{id}`

*Returns the item types, that have the same attribute group mapped as the given attribute type*

<h3 id="get__rest_itemtypes_byallowedattributetype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[itemTypeBasic](#schemaitemtypebasic)|false|none|An item type object for creation.|
|»» name|string|true|none|Unique name of the item type|
|»» backColor|string(color code)|true|none|Color code of the item type|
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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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

## get__rest_connectionrule_{id}_Connections_Count

> Code samples

`GET /rest/connectionrule/{id}/Connections/Count`

*Returns the number of existing connections of the given connection rule*

<h3 id="get__rest_connectionrule_{id}_connections_count-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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
|upperId|path|string(mongo id)|true|Id of the upper item or item type|
|connectionType|path|string(mongo id)|true|Id of the connection type|
|lowerId|path|string(mongo id)|true|Id of the lower item or item type|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|string(mongo id)|true|none|Unique id of the item type in the upper position|
|»» connectionTypeId|string(mongo id)|true|none|Unique id of the connection type|
|»» lowerItemTypeId|string(mongo id)|true|none|Unique id of the item type in the lower position|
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
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not admin user|[error](#schemaerror)|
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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|string(mongo id)|true|none|Unique id of the item type in the upper position|
|»» connectionTypeId|string(mongo id)|true|none|Unique id of the connection type|
|»» lowerItemTypeId|string(mongo id)|true|none|Unique id of the item type in the lower position|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules_ForItemType_{id}

> Code samples

`GET /rest/connectionrules/ForItemType/{id}`

*Return all connection rule objects that belong to the given item type in any position as an array*

<h3 id="get__rest_connectionrules_foritemtype_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|string(mongo id)|true|none|Unique id of the item type in the upper position|
|»» connectionTypeId|string(mongo id)|true|none|Unique id of the connection type|
|»» lowerItemTypeId|string(mongo id)|true|none|Unique id of the item type in the lower position|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules_ForUpperItemType_{upperId}_ForLowerItemType_{lowerId}

> Code samples

`GET /rest/connectionrules/ForUpperItemType/{upperId}/ForLowerItemType/{lowerId}`

*Returns all connection rules that exists between two item types as an array*

<h3 id="get__rest_connectionrules_forupperitemtype_{upperid}_forloweritemtype_{lowerid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|upperId|path|string(mongo id)|true|Id of the upper item or item type|
|lowerId|path|string(mongo id)|true|Id of the lower item or item type|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|string(mongo id)|true|none|Unique id of the item type in the upper position|
|»» connectionTypeId|string(mongo id)|true|none|Unique id of the connection type|
|»» lowerItemTypeId|string(mongo id)|true|none|Unique id of the item type in the lower position|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules_ForUpperItemType_{upperId}

> Code samples

`GET /rest/connectionrules/ForUpperItemType/{upperId}`

*Returns all connection rules that contain the given upper item type*

<h3 id="get__rest_connectionrules_forupperitemtype_{upperid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|upperId|path|string(mongo id)|true|Id of the upper item or item type|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|string(mongo id)|true|none|Unique id of the item type in the upper position|
|»» connectionTypeId|string(mongo id)|true|none|Unique id of the connection type|
|»» lowerItemTypeId|string(mongo id)|true|none|Unique id of the item type in the lower position|
|»» maxConnectionsToUpper|integer(int32)|true|none|Maximum nunber of connections, that an item of the lower type can have with items of the upper type|
|»» maxConnectionsToLower|integer(int32)|true|none|Maximum nunber of connections, that an item of the upper type can have with items of the lower type|
|»» validationExpression|string(regular expression)|true|none|Regular expression that is used for validation of attribute values|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
bearerAuth
</aside>

## get__rest_connectionrules_ForLowerItemType_{lowerId}

> Code samples

`GET /rest/connectionrules/ForLowerItemType/{lowerId}`

*Returns all connection rules that that contain the given lower item type*

<h3 id="get__rest_connectionrules_forloweritemtype_{lowerid}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|lowerId|path|string(mongo id)|true|Id of the lower item or item type|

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
|»» id|string(mongo id)|true|none|Unique id|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[connectionRuleBasic](#schemaconnectionrulebasic)|false|none|A connection rule object for creating. It allows connections between items of two different types.|
|»» upperItemTypeId|string(mongo id)|true|none|Unique id of the item type in the upper position|
|»» connectionTypeId|string(mongo id)|true|none|Unique id of the connection type|
|»» lowerItemTypeId|string(mongo id)|true|none|Unique id of the item type in the lower position|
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
|»»» id|string(mongo id)|true|none|Unique id|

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
|»»» attributeGroupId|string(mongo id)|true|none|id of the attribute group to which the attribute type belongs|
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
|»»» backColor|string(color code)|true|none|Color code of the item type|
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
|»»» upperItemTypeId|string(mongo id)|true|none|Unique id of the item type in the upper position|
|»»» connectionTypeId|string(mongo id)|true|none|Unique id of the connection type|
|»»» lowerItemTypeId|string(mongo id)|true|none|Unique id of the item type in the lower position|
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
|» typeId|body|string(mongo id)|true|Id of the item type|
|» attributes|body|[object]|false|Attributes of the item|
|»» typeId|body|string(mongo id)|false|Id of the attribute type, must be allowd by the item type|
|»» value|body|string|false|Value of the item type, must match the regex pattern of the validation expression of the attribute type|
|» links|body|[object]|false|Links to external websites for the item|
|»» uri|body|string(url)|false|Url of the link, must be http or https|
|»» description|body|string|false|Description for the uri|
|» users|body|[string]|false|List of the users that are responsible for the item, i.e. are able to change it|
|» connectionsToUpper|body|[object]|false|Data for full connections to create|
|»» ruleId|body|string(mongo id)|false|Id of the connection rule. Rule must contain given item type as lower item type.|
|»» typeId|body|string(mongo id)|false|Id of the connection type. If set, it must be equal to the connection type of the rule.|
|»» targetId|body|string(mongo id)|false|Id of the configuration item to connect. Type of the target item must comply to upper item type in connection rule.|
|»» description|body|string|false|Connection description, must match the validation expression of the rule.|
|» connectionsToLower|body|[object]|false|Data for full connections to create|
|»» ruleId|body|string(mongo id)|false|Id of the connection rule. Rule must contain given item type as upper item type.|
|»» typeId|body|string(mongo id)|false|Id of the connection type. If set, it must be equal to the connection type of the rule.|
|»» targetId|body|string(mongo id)|false|Id of the configuration item to connect. Type of the target item must comply to lower item type in connection rule.|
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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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
|id|path|string(mongo id)|true|Id of the object|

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

## search__rest_configurationItem_{id}

> Code samples

`SEARCH /rest/configurationItem/{id}`

*Search for specific items along connections, beginning at the given configuration item type*

<h3 id="search__rest_configurationitem_{id}-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string(mongo id)|true|Id of the object|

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

<h3 id="search__rest_configurationitem_{id}-responses">Responses</h3>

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

## post__rest_import_ConvertFileToTable

> Code samples

`POST /rest/import/ConvertFileToTable`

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

## put__rest_import_DataTable

> Code samples

`PUT /rest/import/DataTable`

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
|» itemTypeId|body|string(mongo id)|true|Unique id of the item type that will be imported|
|» columns|body|[object]|true|none|
|»» targetType|body|string|true|Type of the column to be imported|
|»» targetId|body|string(mongo id)|false|Unique id of the item or attribute that will be imported|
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
|id|string(mongo id)|true|none|Unique id|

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
|attributeGroupId|string(mongo id)|true|none|id of the attribute group to which the attribute type belongs|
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
|backColor|string(color code)|true|none|Color code of the item type|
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
|upperItemTypeId|string(mongo id)|true|none|Unique id of the item type in the upper position|
|connectionTypeId|string(mongo id)|true|none|Unique id of the connection type|
|lowerItemTypeId|string(mongo id)|true|none|Unique id of the item type in the lower position|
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
|typeId|string(mongo id)|true|none|Id of the item type|
|attributes|[object]|false|none|Attributes of the item|
|» typeId|string(mongo id)|false|none|Id of the attribute type, must be allowd by the item type|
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
|id|string(mongo id)|true|none|Id of the connection.|
|ruleId|string(mongo id)|true|none|Id of the connection rule. Rule must contain given item type as target (upper or lower) item type.|
|typeId|string(mongo id)|false|none|Id of the connection type. If set, it must be equal to the connection type of the rule.|
|type|string|false|none|Name of the connection type in the target's direction, i.e. forward for connections to lower and reverse for connections to upper.|
|targetId|string(mongo id)|true|none|Id of the configuration item to connect. Type of the target item must comply to target item type in connection rule.|
|targetTypeId|string(mongo id)|false|none|Id of the item type of the connection rule.|
|targetName|string|false|none|Name of the target configuration item.|
|targetColor|string(color code)|false|none|Color code of the target item type|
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

