---
title: AutofillHints
slug: AutofillHints-class
---

不同平台上常用的自动填充提示字符串集合。

每个提示都在至少一个受支持的平台上预定义。有关它们在各平台上的可用性，以及每个自动填充提示对应的平台值，请参阅相应文档。

## 静态属性

### addressCity

该输入字段期望一个地址所在的市镇（城市/城镇）。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_POSTAL_ADDRESS_LOCALITY](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_POSTAL_ADDRESS_LOCALITY)。
- iOS：[addressCity](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- 其他情况下，会按原样使用该提示字符串。

### addressCityAndState

该输入字段期望一个城市名称与州名称的组合。

此提示会在不同平台上转换为以下值：

- iOS：[addressCityAndState](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- 其他情况下，会按原样使用该提示字符串。

### addressState

该输入字段期望一个地区/州。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_POSTAL_ADDRESS_REGION](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_POSTAL_ADDRESS_REGION)。
- iOS：[addressState](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- 其他情况下，会按原样使用该提示字符串。

### birthday

该输入字段期望一个人的完整出生日期。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_BIRTH_DATE_FULL](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_BIRTH_DATE_FULL)。
- Web：["bday"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### birthdayDay

该输入字段期望一个人出生的日（几号）。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_BIRTH_DATE_DAY](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_BIRTH_DATE_DAY)。
- Web：["bday-day"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### birthdayMonth

该输入字段期望一个人出生的月份。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_BIRTH_DATE_MONTH](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_BIRTH_DATE_MONTH)。
- Web：["bday-month"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### birthdayYear

该输入字段期望一个人的出生年份。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_BIRTH_DATE_YEAR](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_BIRTH_DATE_YEAR)。
- Web：["bday-year"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### countryCode

该输入字段期望一个 [ISO 3166-1-alpha-2](https://www.iso.org/standard/63545.html) 国家代码。

此提示会在不同平台上转换为以下值：

- Web：["country"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### countryName

该输入字段期望一个国家名称。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_POSTAL_ADDRESS_COUNTRY](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_POSTAL_ADDRESS_COUNTRY)。
- iOS：[countryName](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["country-name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardExpirationDate

该输入字段期望一个信用卡有效期。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_CREDIT_CARD_NUMBER](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_CREDIT_CARD_NUMBER)。
- Web：["cc-exp"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardExpirationDay

该输入字段期望一个信用卡有效期的日。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_CREDIT_CARD_EXPIRATION_DAY](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_CREDIT_CARD_EXPIRATION_DAY)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardExpirationMonth

该输入字段期望一个信用卡有效期的月。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_CREDIT_CARD_EXPIRATION_MONTH](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_CREDIT_CARD_EXPIRATION_MONTH)。
- Web：["cc-exp-month"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardExpirationYear

该输入字段期望一个信用卡有效期的年。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_CREDIT_CARD_EXPIRATION_YEAR](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_CREDIT_CARD_EXPIRATION_YEAR)。
- Web：["cc-exp-year"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardFamilyName

该输入字段期望信用卡上持卡人的姓（家族姓氏）。

此提示会在不同平台上转换为以下值：

- Web：["cc-family-name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardGivenName

该输入字段期望信用卡上持卡人的名（名字）。

此提示会在不同平台上转换为以下值：

- Web：["cc-given-name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardMiddleName

该输入字段期望信用卡上持卡人的中间名。

此提示会在不同平台上转换为以下值：

- Web：["cc-additional-name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardName

该输入字段期望信用卡上持卡人的全名。

此提示会在不同平台上转换为以下值：

- Web：["cc-name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardNumber

该输入字段期望一个信用卡号。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_CREDIT_CARD_NUMBER](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_CREDIT_CARD_NUMBER)。
- iOS：[creditCardNumber](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["cc-number"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardSecurityCode

该输入字段期望一个信用卡安全码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_CREDIT_CARD_SECURITY_CODE](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_CREDIT_CARD_SECURITY_CODE)。
- Web：["cc-csc"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### creditCardType

该输入字段期望信用卡的类型，例如“Visa”。

此提示会在不同平台上转换为以下值：

- Web：["cc-type"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### email

该输入字段期望一个电子邮件地址。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_EMAIL_ADDRESS](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_EMAIL_ADDRESS)。
- iOS：[emailAddress](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["email"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### emailOTPCode

该输入字段期望一个邮箱一次性验证码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_EMAIL_OTP](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_EMAIL_OTP)。
- 其他情况下，会按原样使用该提示字符串。

### familyName

该输入字段期望一个人的姓（家族姓氏）。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PERSON_NAME_FAMILY](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PERSON_NAME_FAMILY)。
- iOS：[familyName](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["family-name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### fullStreetAddress

该输入字段期望一个能完整标识一个位置的街道地址。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_POSTAL_ADDRESS_STREET_ADDRESS](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_POSTAL_ADDRESS_STREET_ADDRESS)。
- iOS：[fullStreetAddress](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["street-address"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### gender

该输入字段期望一个性别。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_GENDER](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_GENDER)。
- Web：["sex"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### givenName

该输入字段期望一个人的名（名字）。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PERSON_NAME_GIVEN](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PERSON_NAME_GIVEN)。
- iOS：[givenName](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["given-name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### impp

该输入字段期望一个代表即时通讯协议端点的 URL。

此提示会在不同平台上转换为以下值：

- Web：["impp"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### jobTitle

该输入字段期望一个职位名称。

此提示会在不同平台上转换为以下值：

- iOS：[jobTitle](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["organization-title"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### language

该输入字段期望用户的首选语言。

此提示会在不同平台上转换为以下值：

- Web：["language"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### location

该输入字段期望一个位置，例如一个兴趣点、一个地址，或其他标识位置的方式。

此提示会在不同平台上转换为以下值：

- iOS：[location](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- 其他情况下，会按原样使用该提示字符串。

### middleInitial

该输入字段期望一个人的中间名首字母。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PERSON_NAME_MIDDLE_INITIAL](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PERSON_NAME_MIDDLE_INITIAL)。
- 其他情况下，会按原样使用该提示字符串。

### middleName

该输入字段期望一个人的中间名。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PERSON_NAME_MIDDLE](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PERSON_NAME_MIDDLE)。
- iOS：[middleName](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["additional-name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### name

该输入字段期望一个人的全名。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PERSON_NAME](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PERSON_NAME)。
- iOS：[name](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["name"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### namePrefix

该输入字段期望一个人的名称前缀或头衔，例如“Dr.”。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PERSON_NAME_PREFIX](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PERSON_NAME_PREFIX)。
- iOS：[namePrefix](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["honorific-prefix"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### nameSuffix

该输入字段期望一个人的名称后缀，例如“Jr.”。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PERSON_NAME_SUFFIX](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PERSON_NAME_SUFFIX)。
- iOS：[nameSuffix](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["honorific-suffix"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### newPassword

该输入字段期望一个用于保存/更新的新创建密码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_NEW_PASSWORD](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_NEW_PASSWORD)。
- iOS：[newPassword](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["new-password"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### newUsername

该输入字段期望一个用于保存/更新的新创建用户名。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_NEW_USERNAME](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_NEW_USERNAME)。
- 其他情况下，会按原样使用该提示字符串。

### nickname

该输入字段期望一个昵称。

此提示会在不同平台上转换为以下值：

- iOS：[nickname](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["nickname"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### oneTimeCode

该输入字段期望一个短信一次性验证码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_SMS_OTP](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_SMS_OTP)。
- iOS：[oneTimeCode](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["one-time-code"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### organizationName

该输入字段期望与该字段相关联的其他字段中的人物、地址或联系信息相对应的组织名称。

此提示会在不同平台上转换为以下值：

- iOS：[organizationName](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["organization"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### password

该输入字段期望一个密码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PASSWORD](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PASSWORD)。
- iOS：[password](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["current-password"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### photo

该输入字段期望与该字段相关联的其他字段中的公司、人物、地址或联系信息相对应的照片、图标或其他图片。

此提示会在不同平台上转换为以下值：

- Web：["photo"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### postalAddress

该输入字段期望一个邮政地址。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_POSTAL_ADDRESS](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_POSTAL_ADDRESS)。
- 其他情况下，会按原样使用该提示字符串。

### postalAddressExtended

该输入字段期望一个辅助地址详情。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_POSTAL_ADDRESS_EXTENDED_ADDRESS](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_POSTAL_ADDRESS_EXTENDED_ADDRESS)。
- 其他情况下，会按原样使用该提示字符串。

### postalAddressExtendedPostalCode

该输入字段期望一个扩展邮政编码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_POSTAL_ADDRESS_EXTENDED_POSTAL_CODE](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_POSTAL_ADDRESS_EXTENDED_POSTAL_CODE)。
- 其他情况下，会按原样使用该提示字符串。

### postalCode

该输入字段期望一个邮政编码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_POSTAL_CODE](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_POSTAL_CODE)。
- iOS：[postalCode](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["postal-code"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### streetAddressLevel1

地址中的第一级行政区划。这通常是地址所在的省。在美国，这是州。在瑞士，是州（canton）。在英国，是邮政城镇。

此提示会在不同平台上转换为以下值：

- Web：["address-level1"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### streetAddressLevel2

第二级行政区划，用于至少包含两级行政区划的地址。在有两级行政区划的国家，这通常是地址所在的城市、城镇、村庄或其他地方。

此提示会在不同平台上转换为以下值：

- Web：["address-level2"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### streetAddressLevel3

第三级行政区划，用于至少包含三级行政区划的地址。

此提示会在不同平台上转换为以下值：

- Web：["address-level3"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### streetAddressLevel4

最细粒度的行政区划，用于具有四级行政区划的地址。

此提示会在不同平台上转换为以下值：

- Web：["address-level4"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### streetAddressLine1

该输入字段期望街道地址的第一行。

此提示会在不同平台上转换为以下值：

- iOS：[streetAddressLine1](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["address-line1"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### streetAddressLine2

该输入字段期望街道地址的第二行。

此提示会在不同平台上转换为以下值：

- iOS：[streetAddressLine2](https://developer.apple.com/documentation/uikit/uitextcontenttype)。从 iOS 14.2 起，此提示不会触发自动填充。
- Web：["address-line2"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### streetAddressLine3

该输入字段期望街道地址的第三行。

此提示会在不同平台上转换为以下值：

- Web：["address-line3"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### sublocality

该输入字段期望一个次级行政区。

此提示会在不同平台上转换为以下值：

- iOS：[sublocality](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumber

该输入字段期望一个电话号码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PHONE_NUMBER](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PHONE_NUMBER)。
- iOS：[telephoneNumber](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["tel"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumberAreaCode

该输入字段期望电话号码的区号，若适用则应用了国内前缀。

此提示会在不同平台上转换为以下值：

- Web：["tel-area-code"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumberCountryCode

该输入字段期望一个电话号码的国家代码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PHONE_COUNTRY_CODE](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PHONE_COUNTRY_CODE)。
- Web：["tel-country-code"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumberDevice

该输入字段期望当前设备的电话号码，通常用于注册/一次性验证码流程。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PHONE_NUMBER_DEVICE](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PHONE_NUMBER_DEVICE)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumberExtension

该输入字段期望电话号码的内部分机号。

此提示会在不同平台上转换为以下值：

- Web：["tel-extension"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumberLocal

该输入字段期望一个不含国家代码和区号部分的电话号码。

此提示会在不同平台上转换为以下值：

- Web：["tel-local"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumberLocalPrefix

当区号之后的部分被拆分为两部分时，该输入字段期望电话号码中该部分的第一段。

此提示会在不同平台上转换为以下值：

- Web：["tel-local-prefix"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumberLocalSuffix

当区号之后的部分被拆分为两部分时，该输入字段期望电话号码中该部分的第二段。

此提示会在不同平台上转换为以下值：

- Web：["tel-local-suffix"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### telephoneNumberNational

该输入字段期望一个不含国家代码的电话号码。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_PHONE_NATIONAL](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_PHONE_NATIONAL)。
- Web：["tel-national"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### transactionAmount

用户希望用于该笔交易的金额（例如输入出价或售价时）。

此提示会在不同平台上转换为以下值：

- Web：["transaction-amount"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### transactionCurrency

用户希望该笔交易使用的货币，以 [ISO 4217 货币代码](https://www.iso.org/iso-4217-currency-codes.html)表示。

此提示会在不同平台上转换为以下值：

- Web：["transaction-currency"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### url

该输入字段期望一个 URL。

此提示会在不同平台上转换为以下值：

- iOS：[URL](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["url"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。

### username

该输入字段期望一个用户名或账户名。

此提示会在不同平台上转换为以下值：

- Android：[AUTOFILL_HINT_USERNAME](https://developer.android.com/reference/androidx/autofill/HintConstants#AUTOFILL_HINT_USERNAME)。
- iOS：[username](https://developer.apple.com/documentation/uikit/uitextcontenttype)。
- Web：["username"](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofilling-form-controls:-the-autocomplete-attribute)。
- 其他情况下，会按原样使用该提示字符串。
