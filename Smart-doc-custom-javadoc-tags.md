Since java native javadoc tags are not many, some special scenes cannot use the existing javadoc tag to complete the markup of the document, so smart-doc customizes some javadoc tags.
# custom javadoc tags

tag | description
---|---
 @ignore| The ignore tag is used to filter a field on the request parameter object. After setting, smart-doc does not output the field to the request parameter list.
@required|If you do not use the JSR303 validation specification to validate the parameter fields, you can use the @required tag to annotate the fields of the request parameter object. After the annotation, smart-doc will ask for the field to be required when outputting the parameter list.

# @ignore tag usage
```java
public class User {

    /**
     * name
     */
    private String name;

    /**
     * id card
     */
    private String idCard;

    /**
     * gender
     */
    private int gender;

    /**
     *  create time
     *  @ignore
     */
    private Timestamp createTime;

}


```

In the Spring Boot Controller, User is used as the parameter receiving object. The parameter request document output by smart-doc is as follows:

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| name | string | name | false |
| idCard | string | id card | false |
| gender | int | gender | false|

# @required tag usage

```java
public class User {

    /**
     * name
     */
    private String name;

    /**
     * id card
     * @required
     */
    private String idCard;

    /**
     * gender
     */
    private int gender;

    /**
     *  create time
     *  @ignore
     */
    private Timestamp createTime;

}


```

In the Spring Boot Controller, User is used as the parameter receiving object. The parameter request document output by smart-doc is as follows:

| Parameter | Type | Description | Required |
| --- | --- | --- | --- |
| name | string | name | false |
| idCard | string | id card | true |
| gender | int | gender | false|