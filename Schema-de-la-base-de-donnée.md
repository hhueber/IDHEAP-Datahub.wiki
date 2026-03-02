Schema de la base de donnée :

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

    class District {
        int uid
        string code
        string name
        string name_XX
        Canton canton
        List[Commune] communes
    }
    District --> Canton

    class Commune {
        int uid
        string code
        string name
        string name_XX
        Canton canton
        District district
    }
    Commune --> District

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
        QuestionPerSurvey question
        Optional[QuestionGlobal] question_global
    }
    Option --> QuestionPerSurvey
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
        List[Option] options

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
