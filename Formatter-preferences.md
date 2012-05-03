## alignParameters

Default: `false`

Align class/function parameters in the same column. For example, if `false`, then:

    class Person(name: String,
      age: Int,
      birthdate: Date,
      astrologicalSign: String,
      shoeSize: Int,
      favoriteColor: java.awt.Color)

If `true`, then:

    class Person(name: String,
                 age: Int,
                 birthdate: Date,
                 astrologicalSign: String,
                 shoeSize: Int,
                 favoriteColor: java.awt.Color)
 
This option is disabled if `indentWithTabs` is `true`.