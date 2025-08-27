# Proposition pour la base de données avec les geojson

```mermaid
classDiagram
    class Survey {
        int uid
        string name
        int year
        List[QuestionPerSurvey] questions
    }

    class Canton {
        int uid
        string code
        string name
        string name_XX
        List[District] districts
        List[Commune] communes
    }

    class CantonMap {
        int uid
        int year
        Canton canton
        string type
    }

    class CantonPolygon {
        int uid
        Polygon polygon
        CantonMap cantonMap
    }

    class CantonMultiPolygon {
        int uid
        MultiPolygon polygon
        CantonMap cantonMap
    }

    CantonMap <|-- CantonPolygon
    CantonMap <|-- CantonMultiPolygon

    CantonMap --> Canton

    class District {
        int uid
        string code
        string name
        string name_XX
        Canton canton
        List[Commune] communes
    }
    District --> Canton

    class DistrictMap {
        int uid
        int year
        District district
        string type
    }

    class DistrictPolygon {
        int uid
        Polygon polygon
        DistrictMap districtMap
    }

    class DistrictMultiPolygon {
        int uid
        MultiPolygon polygon
        DistrictMap districtMap
    }

    DistrictMap <|-- DistrictPolygon
    DistrictMap <|-- DistrictMultiPolygon

    DistrictMap --> District

    class Commune {
        int uid
        string code
        string name
        string name_XX
        Canton canton
        District district
    }
    Commune --> District

    class CommuneMap {
        int uid
        int year
        Commune commune
        string type
    }

    class CommunePolygon {
        int uid
        Polygon polygon
        CommuneMap communeMap
    }

    class CommuneMultiPolygon {
        int uid
        MultiPolygon polygon
        CommuneMap communeMap
    }

    CommuneMap <|-- CommunePolygon
    CommuneMap <|-- CommuneMultiPolygon

    CommuneMap --> Commune

    class QuestionCategory {
        int uid
        string label
        Optional[string] text_XX
        List[Option] options
        List[QuestionGlobal] questions_global
        List[QuestionPerSurvey] questions_per_survey
    }

    class Option {
        int uid
        string value
        QuestionCategory question_category
        Optional[string] label
        Optional[string] text_XX
        List[Answer] answers
    }
    Option --> Answer
    Option --> QuestionCategory

    class QuestionGlobal {
        int uid
        string label
        Optional[QuestionCategory] question_category
        Optional[string] text_XX
        List[QuestionPerSurvey] questions_linked
    }
    QuestionGlobal --> QuestionCategory

    class QuestionPerSurvey {
        int uid
        string code
        string label
        Optional[QuestionCategory] question_category
        Optional[string] text_XX
        Survey survey
        Optional[QuestionGlobal] question_global
        List[Answer] answers
    }
    QuestionPerSurvey --> QuestionCategory
    QuestionPerSurvey --> Survey
    QuestionPerSurvey --> QuestionGlobal

    class Answer {
        int uid
        int year
        QuestionPerSurvey question
        Commune commune
        Optional[Option] option
        Optional[string] value
    }
    Answer --> QuestionPerSurvey
    Answer --> Commune
```
