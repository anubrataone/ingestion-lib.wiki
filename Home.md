Welcome to the ingestion-lib wiki!


### Code Structure of ingestion lib

[https://drive.google.com/open?id=1VME8vkP6U-1ZE82i43DLXyE9fO1GYNO_](https://drive.google.com/open?id=1VME8vkP6U-1ZE82i43DLXyE9fO1GYNO_)

### Descriptor format

```


<blueprints>

<group name="">

<var jsonPath="">

<field name="" primary-key=true value= var value/>
 
<field name="" jsonPath=""/> <-- value of the json path is field value, which can be primitive or json node, based on json path expression

<field name="" jsonPath=""> <-- here field value is a json node with two elements id / collection
<blueprint-ref name="bp name" create=true/false  update=true/false query=true>
<field name="" primary-key=true jsonPath=""/>
<field name="" primary-key=true value=""/>
<field name="" value=""/>
<field name="" jsonPath=""/>
</blueprint-ref>
</field>

<for-each jsonPath="">
<field/>

</for-each>

</group>


<blueprint name=<bp name> loadExisting= true/false jsonPath= expression>
<field> name="" primary-key=true value=""  </field>

</blueprint>

<blueprint name=<bp name> loadExisting= true/false jsonPath= expression>
<group name= "" />

</blueprint>



</blueprints>
```
