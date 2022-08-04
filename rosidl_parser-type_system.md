# Type System

**Type System**

```mermaid
classDiagram

class AbstractType {
    <<abstract>>
}

class AbstractNestableType {
    <<abstract>>
}

class AbstractGenericString {
    <<abstract>>
}

class AbstractString {
    <<abstract>>
}

class AbstractWString {
    <<abstract>>
}

class AbstractNestedType {
    <<abstract>>
    + valueType: AbstractNestableType
}

class AbstractSequence {
    <<abstract>>    
}

class BasicType {
    + name: string    
}

class NamedType {
    + name: string
}

class NamespacedType {
    + namespaces: string[]
    + name: string
}

class BoundedString {
    + string: maximumSize
}

class UnboundedString {
    
}

class BoundedWString {
    + string: maximumSize
}

class UnboundedWString {
    
}


class ArrayType {
    + size: string
}

class BoundedSequence {
    + maximumSize: string
}

class UnboundedSequence {
    
}

AbstractType <|-- AbstractNestableType
AbstractNestableType <|-- AbstractGenericString
AbstractGenericString <|-- AbstractString
AbstractGenericString <|-- AbstractWString
AbstractNestableType <|-- BasicType
AbstractNestableType <|-- NamedType
AbstractNestableType <|-- NamespacedType
AbstractString <|-- BoundedString
AbstractString <|-- UnboundedString
AbstractWString <|-- BoundedWString
AbstractWString <|-- UnboundedWString
AbstractType <|-- AbstractNestedType
AbstractNestedType <|-- ArrayType
AbstractNestedType <|-- AbstractSequence
AbstractSequence <|-- BoundedSequence
AbstractSequence <|-- UnboundedSequence
AbstractNestableType <-- AbstractNestedType
```

**ROSIDL**

```mermaid
classDiagram

class Include {
    + locator: string
}

class Annotation {
    + name: string
    + value: string
}

class Member {
    + type: AbstractType
    + name: string
    + annotations: Annotation[]
}

class Structure {
    + namespacedType: NamespacedType
    + members: Member[]
    + annotations: Annocation[]
}

class Constant {
    + type: AbstractType
    + name: string
    + value: string
    + annotations: Annotation[]
}

class Message {
    + structure: Structure
    + constants: Constant[]
}

class Service {
    + type: NamespacedType
    + request: Message
    + response: Message
}

class Action {
    + type: NamespacedType
    + goal: Message
    + result: Message
    + feedback: Message
    + sendGoalService: Service
    + getResultService: Service
    + feedbackMessage: Message
}

class RosInterface {
    <<abstract>>
    + implicitIncludes: Include[]
}

class IdlFile {
    + includes: Include[]
    + typedefMap: AbstractType[AbstractType]
    + data: RosInterface
}

Member *-- Annotation
Structure *-- Annotation
Constant *-- Annotation
Structure *-- Member
Message o-- Structure
Message o-- Constant
Service o-- Message
Action o-- Message
Action o-- Service
RosInterface <|-- Message
RosInterface <|-- Service
RosInterface <|-- Action
IdlFile o-- RosInterface
IdlFile o-- Include
RosInterface o-- Include
```
