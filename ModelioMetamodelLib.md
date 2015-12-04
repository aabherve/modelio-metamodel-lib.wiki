 **ModelioMetamodelLib** is a library providing services to navigate and explore the Modelio 3.4.1 meta-model
This Library has been generated using the **_ModelioMetaGenerator-1.0.0_** tool

### Usage examples :

1. `// Instantiate meta-model`
1. `MMetamodel metamodel = new MMetamodel();`
1.     
1. `// Find "Attribute" metaclass`
1. `MClass mClass = metamodel.getClassByName("Attribute");`
1.   
1. `// Find SuperType of Attribute meta-class`
1. `String superType = "null";`
1. `if(mClass.getMSuperType().size() > 0){`
1.     `superType = mClass.getMSuperType().get(0).getName();`
1. `}`
1. `System.out.println("class " + mClass.getName() + " : " + superType);`
1.   
1. `// Find attibutes of Attribute meta-class`
1. `for(MAttribute mAttr : mClass.getMAttributes()){`
1.     `System.out.println("  - " + mAttr.getName() + " : " + mAttr.getMDataType().getName());`
1. `}`
1.   
1. `// Find dependency of Attribute meta-class`
1. `for(MDependency mDep : mClass.getMDependencys()){`
1.    `System.out.println("  ++ " + mDep.getName() +" : " + mDep.getMClass().getName());`
1. `}`
