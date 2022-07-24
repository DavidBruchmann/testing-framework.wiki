The test of the testing utilities returns this output:

```
There were 20 errors:

1) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::extractMembersFromClassPrintsCodeAsIsInFile
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:71
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:78

2) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::extractMembersFromClassCanIncludeComments
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:71
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:115

3) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::extractMembersFromClassIncludesRequiredUseStatements
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:71
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:145

4) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getUseStatementsPrintsStatementAsIsInFile with data set #0 ('TYPO3\TestingFramework\Core\T...mments', 'use TYPO3\TestingFramework\Co...ility;')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:132
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:165

5) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getUseStatementsPrintsStatementAsIsInFile with data set #1 ('TYPO3\TestingFramework\Core\T...mments', 'use TYPO3\TestingFramework\Co...ility;')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithNoComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:132
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:165

6) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getClassSignaturePrintsSignatureAsIsInFile with data set #0 ('TYPO3\TestingFramework\Core\T...mments', 'class ClassWithComments\n{\n%s\n}')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:187
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:227

7) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getClassSignaturePrintsSignatureAsIsInFile with data set #1 ('TYPO3\TestingFramework\Core\T...mments', 'class ClassWithNoComments\n{\n%s\n}')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithNoComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:187
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:227

8) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getClassSignatureCanIncludeComment
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:187
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:270

9) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getMethodCodePrintsCodeAsIsInFile with data set #0 ('TYPO3\TestingFramework\Core\T...mments', 'getPropertyOne', '    public function getProper...n    }')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:289
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:258
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:340

10) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getMethodCodePrintsCodeAsIsInFile with data set #1 ('TYPO3\TestingFramework\Core\T...mments', 'getPropertyOne', '    public function getProper...n    }')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithNoComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:289
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:258
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:340

11) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getMethodCodeCanIncludeComment
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:289
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:258
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:386

12) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getPropertyCodePrintsCodeAsIsInFile with data set #0 ('TYPO3\TestingFramework\Core\T...mments', 'propertyOne', '    protected string $propertyOne;')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:315
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:406

13) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getPropertyCodePrintsCodeAsIsInFile with data set #1 ('TYPO3\TestingFramework\Core\T...mments', 'propertyWithDefaultValue', '    protected string $propert...alue';')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:315
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:406

14) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getPropertyCodePrintsCodeAsIsInFile with data set #2 ('TYPO3\TestingFramework\Core\T...mments', 'propertyOne', '    protected string $propertyOne;')
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithNoComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:315
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:406

15) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\ClassUtilityTest::getPropertyCodeCanIncludeComment
ReflectionException: Class "TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Fixtures\ClassWithComments" does not exist

typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:108
typo3/vendor/typo3/testing-framework/Classes/Core/Acceptance/Utility/ClassUtility.php:315
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/ClassUtilityTest.php:450

16) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml with data set #0 ('# Comment\nscalar: 'value'\n\...2' }\n', array('scalar'), 'scalar: value')
ArgumentCountError: Too few arguments to function TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml(), 2 passed in typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php on line 36 and exactly 3 expected

typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:34
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:36

17) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml with data set #1 ('# Comment\nscalar: 'value'\n\...2' }\n', array('sequences/1'), 'sequences:\n  1:\n    item1key1: value')
ArgumentCountError: Too few arguments to function TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml(), 2 passed in typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php on line 36 and exactly 3 expected

typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:34
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:36

18) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml with data set #2 ('# Comment\nscalar: 'value'\n\...2' }\n', array('mappings/MyVendor\MyExtension\MyClass'), 'mappings:\n  MyVendor\MyExten... value')
ArgumentCountError: Too few arguments to function TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml(), 2 passed in typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php on line 36 and exactly 3 expected

typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:34
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:36

19) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml with data set #3 ('# Comment\nscalar: 'value'\n\...2' }\n', array('mappings/MyVendor\MyExtension\MyClass', 'mappings/MyVendor\MyExtension...t/key1'), 'mappings:\n  MyVendor\MyExten...value1')
ArgumentCountError: Too few arguments to function TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml(), 2 passed in typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php on line 36 and exactly 3 expected

typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:34
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:36

20) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYamlIncludesFullDataIfFieldsAreEmpty
ArgumentCountError: Too few arguments to function TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\YamlUtilityTest::extractFieldsFromYaml(), 2 passed in typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php on line 92 and exactly 3 expected

typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:34
typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/YamlUtilityTest.php:92

--

There were 3 failures:

1) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\JsonUtilityTest::extractFieldsFromJson with data set #3 ('{\n	"string": "value",\n	"num...}\n}\n', array('string', 'object'), '{\n    "string": "value",\n  ...  }\n}')
Failed asserting that two strings are equal.
--- Expected
+++ Actual
@@ @@
         "number": 3,\n
         "array": [\n
             "value-3-1",\n
-            3.1000000000000001,\n
+            3.1,\n
             {\n
                 "string": "value-3-2-1: value-3-2-2, value-3-2-3",\n
-                "number": 3.2000000000000002\n
+                "number": 3.2\n
             },\n
             "value-3-3"\n
         ]\n
     }\n
 }'

typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/JsonUtilityTest.php:35

2) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\JsonUtilityTest::extractFieldsFromJsonCombinesPrettyJsonAndInlineJson
Failed asserting that two strings are equal.
--- Expected
+++ Actual
@@ @@
     "object": {\n
         "string": "value-3",\n
         "number": 3,\n
-        "array": ["value-3-1", 3.1000000000000001, {"string": "value-3-2-1: value-3-2-2, value-3-2-3", "number": 3.2000000000000002}, "value-3-3"]\n
+        "array": ["value-3-1", 3.1, {"string": "value-3-2-1: value-3-2-2, value-3-2-3", "number": 3.2}, "value-3-3"]\n
     }\n
 }'

typo3/vendor/typo3/testing-framework/Tests/Unit/Core/Functional/Framework/Acceptance/Utility/JsonUtilityTest.php:116

3) TYPO3\TestingFramework\Core\Tests\Unit\Functional\Framework\Acceptance\Utility\XmlUtilityTest::extractNodesFromXmlTriggersErrorIfXmlIsEmpty
Failed asserting that exception message 'DOMDocument::loadXML(): Argument #1 ($source) must not be empty' contains 'DOMDocument::loadXML(): Empty string supplied as input'.

ERRORS!
Tests: 73, Assertions: 278, Errors: 20, Failures: 3.
ERROR: 2
Removing local_unit_run_5d119017eb77 ... done
Removing network local_default

```
