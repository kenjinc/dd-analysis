analysis
================

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.1.4     ✔ readr     2.1.5
    ## ✔ forcats   1.0.0     ✔ stringr   1.5.1
    ## ✔ ggplot2   3.5.1     ✔ tibble    3.2.1
    ## ✔ lubridate 1.9.3     ✔ tidyr     1.3.1
    ## ✔ purrr     1.0.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
dd_data <- read.csv("/Users/kenjinchang/github/dd-analysis/data/dd-data.csv") 
dd_data 
```

    ##         site                                     control_dish
    ## 1   Michigan                                      Sauce Pesto
    ## 2   Michigan                                      Sauce Pesto
    ## 3   Michigan                                      Sauce Pesto
    ## 4   Michigan                                      Sauce Pesto
    ## 5   Michigan                                      Sauce Pesto
    ## 6   Michigan                                      Sauce Pesto
    ## 7   Michigan                                       Rice Pilaf
    ## 8   Michigan                                       Rice Pilaf
    ## 9   Michigan                                       Rice Pilaf
    ## 10  Michigan                                       Rice Pilaf
    ## 11  Michigan                                       Rice Pilaf
    ## 12  Michigan                                       Rice Pilaf
    ## 13  Michigan                               Rice Lemon Parsley
    ## 14  Michigan                               Rice Lemon Parsley
    ## 15  Michigan                               Rice Lemon Parsley
    ## 16  Michigan                               Rice Lemon Parsley
    ## 17  Michigan                               Rice Lemon Parsley
    ## 18  Michigan                               Rice Lemon Parsley
    ## 19  Michigan                                   Gravy Mushroom
    ## 20  Michigan                                   Gravy Mushroom
    ## 21  Michigan                                   Gravy Mushroom
    ## 22  Michigan                                   Gravy Mushroom
    ## 23  Michigan                                   Gravy Mushroom
    ## 24  Michigan                                   Gravy Mushroom
    ## 25  Michigan                               Slaw Sesame Ginger
    ## 26  Michigan                               Slaw Sesame Ginger
    ## 27  Michigan                               Slaw Sesame Ginger
    ## 28  Michigan                               Slaw Sesame Ginger
    ## 29  Michigan                               Slaw Sesame Ginger
    ## 30  Michigan                               Slaw Sesame Ginger
    ## 31  Michigan                                Rice Medium Grain
    ## 32  Michigan                                Rice Medium Grain
    ## 33  Michigan                                Rice Medium Grain
    ## 34  Michigan                                Rice Medium Grain
    ## 35  Michigan                                Rice Medium Grain
    ## 36  Michigan                                Rice Medium Grain
    ## 37  Michigan                                Sauce Chimichurri
    ## 38  Michigan                                Sauce Chimichurri
    ## 39  Michigan                                Sauce Chimichurri
    ## 40  Michigan                                Sauce Chimichurri
    ## 41  Michigan                                Sauce Chimichurri
    ## 42  Michigan                                Sauce Chimichurri
    ## 43  Michigan                               Cilantro Lime Slaw
    ## 44  Michigan                               Cilantro Lime Slaw
    ## 45  Michigan                               Cilantro Lime Slaw
    ## 46  Michigan                               Cilantro Lime Slaw
    ## 47  Michigan                               Cilantro Lime Slaw
    ## 48  Michigan                               Cilantro Lime Slaw
    ## 49  Michigan                                    Fajita Shrimp
    ## 50  Michigan                                    Fajita Shrimp
    ## 51  Michigan                                    Fajita Shrimp
    ## 52  Michigan                                    Fajita Shrimp
    ## 53  Michigan                                    Fajita Shrimp
    ## 54  Michigan                                    Fajita Shrimp
    ## 55  Michigan                         Rice White Lime Cilantro
    ## 56  Michigan                         Rice White Lime Cilantro
    ## 57  Michigan                         Rice White Lime Cilantro
    ## 58  Michigan                         Rice White Lime Cilantro
    ## 59  Michigan                         Rice White Lime Cilantro
    ## 60  Michigan                         Rice White Lime Cilantro
    ## 61  Michigan                      Beef Cubes Taco Shredded BU
    ## 62  Michigan                      Beef Cubes Taco Shredded BU
    ## 63  Michigan                      Beef Cubes Taco Shredded BU
    ## 64  Michigan                      Beef Cubes Taco Shredded BU
    ## 65  Michigan                      Beef Cubes Taco Shredded BU
    ## 66  Michigan                      Beef Cubes Taco Shredded BU
    ## 67  Michigan                               Rice Mexican Salsa
    ## 68  Michigan                               Rice Mexican Salsa
    ## 69  Michigan                               Rice Mexican Salsa
    ## 70  Michigan                               Rice Mexican Salsa
    ## 71  Michigan                               Rice Mexican Salsa
    ## 72  Michigan                               Rice Mexican Salsa
    ## 73  Michigan                         Penne Baked W/ Meatballs
    ## 74  Michigan                         Penne Baked W/ Meatballs
    ## 75  Michigan                         Penne Baked W/ Meatballs
    ## 76  Michigan                         Penne Baked W/ Meatballs
    ## 77  Michigan                         Penne Baked W/ Meatballs
    ## 78  Michigan                         Penne Baked W/ Meatballs
    ## 79  Michigan                       Chicken Thigh Tikka Masala
    ## 80  Michigan                       Chicken Thigh Tikka Masala
    ## 81  Michigan                       Chicken Thigh Tikka Masala
    ## 82  Michigan                       Chicken Thigh Tikka Masala
    ## 83  Michigan                       Chicken Thigh Tikka Masala
    ## 84  Michigan                       Chicken Thigh Tikka Masala
    ## 85  Michigan                          Chicken Thigh Gyro Meat
    ## 86  Michigan                          Chicken Thigh Gyro Meat
    ## 87  Michigan                          Chicken Thigh Gyro Meat
    ## 88  Michigan                          Chicken Thigh Gyro Meat
    ## 89  Michigan                          Chicken Thigh Gyro Meat
    ## 90  Michigan                          Chicken Thigh Gyro Meat
    ## 91  Michigan                                  Salad Tabbouleh
    ## 92  Michigan                                  Salad Tabbouleh
    ## 93  Michigan                                  Salad Tabbouleh
    ## 94  Michigan                                  Salad Tabbouleh
    ## 95  Michigan                                  Salad Tabbouleh
    ## 96  Michigan                                  Salad Tabbouleh
    ## 97  Maryland                            Mojo Cuban Roast Pork
    ## 98  Maryland                            Mojo Cuban Roast Pork
    ## 99  Maryland                            Mojo Cuban Roast Pork
    ## 100 Maryland                            Mojo Cuban Roast Pork
    ## 101 Maryland                            Mojo Cuban Roast Pork
    ## 102 Maryland                            Mojo Cuban Roast Pork
    ## 103 Maryland                            Mojo Cuban Roast Pork
    ## 104 Maryland                            Mojo Cuban Roast Pork
    ## 105 Maryland                            Mojo Cuban Roast Pork
    ## 106 Maryland                         Chicken Fajita Casserole
    ## 107 Maryland                         Chicken Fajita Casserole
    ## 108 Maryland                         Chicken Fajita Casserole
    ## 109 Maryland                         Chicken Fajita Casserole
    ## 110 Maryland                         Chicken Fajita Casserole
    ## 111 Maryland                         Chicken Fajita Casserole
    ## 112 Maryland                         Chicken Fajita Casserole
    ## 113 Maryland                         Chicken Fajita Casserole
    ## 114 Maryland                         Chicken Fajita Casserole
    ## 115 Maryland                                  Chorizo Sausage
    ## 116 Maryland                                  Chorizo Sausage
    ## 117 Maryland                                  Chorizo Sausage
    ## 118 Maryland                                  Chorizo Sausage
    ## 119 Maryland                                  Chorizo Sausage
    ## 120 Maryland                                  Chorizo Sausage
    ## 121 Maryland                                  Chorizo Sausage
    ## 122 Maryland                                  Chorizo Sausage
    ## 123 Maryland                                  Chorizo Sausage
    ## 124 Maryland                         Southwest Enchilada Bake
    ## 125 Maryland                         Southwest Enchilada Bake
    ## 126 Maryland                         Southwest Enchilada Bake
    ## 127 Maryland                         Southwest Enchilada Bake
    ## 128 Maryland                         Southwest Enchilada Bake
    ## 129 Maryland                         Southwest Enchilada Bake
    ## 130 Maryland                         Southwest Enchilada Bake
    ## 131 Maryland                         Southwest Enchilada Bake
    ## 132 Maryland                         Southwest Enchilada Bake
    ## 133 Maryland                            Ground Beef Taco Meat
    ## 134 Maryland                            Ground Beef Taco Meat
    ## 135 Maryland                            Ground Beef Taco Meat
    ## 136 Maryland                            Ground Beef Taco Meat
    ## 137 Maryland                            Ground Beef Taco Meat
    ## 138 Maryland                            Ground Beef Taco Meat
    ## 139 Maryland                            Ground Beef Taco Meat
    ## 140 Maryland                            Ground Beef Taco Meat
    ## 141 Maryland                            Ground Beef Taco Meat
    ## 142 Maryland                                 Enchilada Suizas
    ## 143 Maryland                                 Enchilada Suizas
    ## 144 Maryland                                 Enchilada Suizas
    ## 145 Maryland                                 Enchilada Suizas
    ## 146 Maryland                                 Enchilada Suizas
    ## 147 Maryland                                 Enchilada Suizas
    ## 148 Maryland                                 Enchilada Suizas
    ## 149 Maryland                                 Enchilada Suizas
    ## 150 Maryland                                 Enchilada Suizas
    ## 151 Maryland                                    Pork Carnitas
    ## 152 Maryland                                    Pork Carnitas
    ## 153 Maryland                                    Pork Carnitas
    ## 154 Maryland                                    Pork Carnitas
    ## 155 Maryland                                    Pork Carnitas
    ## 156 Maryland                                    Pork Carnitas
    ## 157 Maryland                                    Pork Carnitas
    ## 158 Maryland                                    Pork Carnitas
    ## 159 Maryland                                    Pork Carnitas
    ## 160 Maryland                  Ground Beef Enchilada Casserole
    ## 161 Maryland                  Ground Beef Enchilada Casserole
    ## 162 Maryland                  Ground Beef Enchilada Casserole
    ## 163 Maryland                  Ground Beef Enchilada Casserole
    ## 164 Maryland                  Ground Beef Enchilada Casserole
    ## 165 Maryland                  Ground Beef Enchilada Casserole
    ## 166 Maryland                  Ground Beef Enchilada Casserole
    ## 167 Maryland                  Ground Beef Enchilada Casserole
    ## 168 Maryland                  Ground Beef Enchilada Casserole
    ## 169 Maryland                         Chicken Enchiladas Verde
    ## 170 Maryland                         Chicken Enchiladas Verde
    ## 171 Maryland                         Chicken Enchiladas Verde
    ## 172 Maryland                         Chicken Enchiladas Verde
    ## 173 Maryland                         Chicken Enchiladas Verde
    ## 174 Maryland                         Chicken Enchiladas Verde
    ## 175 Maryland                         Chicken Enchiladas Verde
    ## 176 Maryland                         Chicken Enchiladas Verde
    ## 177 Maryland                         Chicken Enchiladas Verde
    ## 178 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 179 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 180 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 181 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 182 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 183 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 184 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 185 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 186 Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 187 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 188 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 189 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 190 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 191 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 192 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 193 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 194 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 195 Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 196 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 197 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 198 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 199 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 200 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 201 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 202 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 203 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 204 Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 205 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 206 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 207 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 208 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 209 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 210 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 211 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 212 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 213 Maryland            Roasted Dijon Beets Apples and Fennel
    ## 214 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 215 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 216 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 217 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 218 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 219 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 220 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 221 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 222 Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 223 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 224 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 225 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 226 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 227 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 228 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 229 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 230 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 231 Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 232 Maryland                Garlic and Onion Roasted Rutabaga
    ## 233 Maryland                Garlic and Onion Roasted Rutabaga
    ## 234 Maryland                Garlic and Onion Roasted Rutabaga
    ## 235 Maryland                Garlic and Onion Roasted Rutabaga
    ## 236 Maryland                Garlic and Onion Roasted Rutabaga
    ## 237 Maryland                Garlic and Onion Roasted Rutabaga
    ## 238 Maryland                Garlic and Onion Roasted Rutabaga
    ## 239 Maryland                Garlic and Onion Roasted Rutabaga
    ## 240 Maryland                Garlic and Onion Roasted Rutabaga
    ## 241 Maryland                Cajun Roasted Fingerling Potatoes
    ## 242 Maryland                Cajun Roasted Fingerling Potatoes
    ## 243 Maryland                Cajun Roasted Fingerling Potatoes
    ## 244 Maryland                Cajun Roasted Fingerling Potatoes
    ## 245 Maryland                Cajun Roasted Fingerling Potatoes
    ## 246 Maryland                Cajun Roasted Fingerling Potatoes
    ## 247 Maryland                Cajun Roasted Fingerling Potatoes
    ## 248 Maryland                Cajun Roasted Fingerling Potatoes
    ## 249 Maryland                Cajun Roasted Fingerling Potatoes
    ## 250 Maryland                        Roasted Beets and Spinach
    ## 251 Maryland                        Roasted Beets and Spinach
    ## 252 Maryland                        Roasted Beets and Spinach
    ## 253 Maryland                        Roasted Beets and Spinach
    ## 254 Maryland                        Roasted Beets and Spinach
    ## 255 Maryland                        Roasted Beets and Spinach
    ## 256 Maryland                        Roasted Beets and Spinach
    ## 257 Maryland                        Roasted Beets and Spinach
    ## 258 Maryland                        Roasted Beets and Spinach
    ##                                                     intervention_dish
    ## 1                                              Sauce Watercress Pesto
    ## 2                                              Sauce Watercress Pesto
    ## 3                                              Sauce Watercress Pesto
    ## 4                                              Sauce Watercress Pesto
    ## 5                                              Sauce Watercress Pesto
    ## 6                                              Sauce Watercress Pesto
    ## 7                                                        Salad Quinoa
    ## 8                                                        Salad Quinoa
    ## 9                                                        Salad Quinoa
    ## 10                                                       Salad Quinoa
    ## 11                                                       Salad Quinoa
    ## 12                                                       Salad Quinoa
    ## 13                                                    Rice Wild Pilaf
    ## 14                                                    Rice Wild Pilaf
    ## 15                                                    Rice Wild Pilaf
    ## 16                                                    Rice Wild Pilaf
    ## 17                                                    Rice Wild Pilaf
    ## 18                                                    Rice Wild Pilaf
    ## 19                                             Gravy Maitake Mushroom
    ## 20                                             Gravy Maitake Mushroom
    ## 21                                             Gravy Maitake Mushroom
    ## 22                                             Gravy Maitake Mushroom
    ## 23                                             Gravy Maitake Mushroom
    ## 24                                             Gravy Maitake Mushroom
    ## 25                                          Slaw Ginger Sesame Jicama
    ## 26                                          Slaw Ginger Sesame Jicama
    ## 27                                          Slaw Ginger Sesame Jicama
    ## 28                                          Slaw Ginger Sesame Jicama
    ## 29                                          Slaw Ginger Sesame Jicama
    ## 30                                          Slaw Ginger Sesame Jicama
    ## 31                                                          SF Quinoa
    ## 32                                                          SF Quinoa
    ## 33                                                          SF Quinoa
    ## 34                                                          SF Quinoa
    ## 35                                                          SF Quinoa
    ## 36                                                          SF Quinoa
    ## 37                                       Sauce Chimichurri Watercress
    ## 38                                       Sauce Chimichurri Watercress
    ## 39                                       Sauce Chimichurri Watercress
    ## 40                                       Sauce Chimichurri Watercress
    ## 41                                       Sauce Chimichurri Watercress
    ## 42                                       Sauce Chimichurri Watercress
    ## 43                                          Slaw Cilantro Lime Jicama
    ## 44                                          Slaw Cilantro Lime Jicama
    ## 45                                          Slaw Cilantro Lime Jicama
    ## 46                                          Slaw Cilantro Lime Jicama
    ## 47                                          Slaw Cilantro Lime Jicama
    ## 48                                          Slaw Cilantro Lime Jicama
    ## 49                                     Fajita Filling Shrimp Mushroom
    ## 50                                     Fajita Filling Shrimp Mushroom
    ## 51                                     Fajita Filling Shrimp Mushroom
    ## 52                                     Fajita Filling Shrimp Mushroom
    ## 53                                     Fajita Filling Shrimp Mushroom
    ## 54                                     Fajita Filling Shrimp Mushroom
    ## 55                                               Quinoa Cilantro Lime
    ## 56                                               Quinoa Cilantro Lime
    ## 57                                               Quinoa Cilantro Lime
    ## 58                                               Quinoa Cilantro Lime
    ## 59                                               Quinoa Cilantro Lime
    ## 60                                               Quinoa Cilantro Lime
    ## 61                                               Taco Beef Black Bean
    ## 62                                               Taco Beef Black Bean
    ## 63                                               Taco Beef Black Bean
    ## 64                                               Taco Beef Black Bean
    ## 65                                               Taco Beef Black Bean
    ## 66                                               Taco Beef Black Bean
    ## 67                                               Quinoa Mexican Salsa
    ## 68                                               Quinoa Mexican Salsa
    ## 69                                               Quinoa Mexican Salsa
    ## 70                                               Quinoa Mexican Salsa
    ## 71                                               Quinoa Mexican Salsa
    ## 72                                               Quinoa Mexican Salsa
    ## 73                                       Penne W/ Meatballs Rice Wild
    ## 74                                       Penne W/ Meatballs Rice Wild
    ## 75                                       Penne W/ Meatballs Rice Wild
    ## 76                                       Penne W/ Meatballs Rice Wild
    ## 77                                       Penne W/ Meatballs Rice Wild
    ## 78                                       Penne W/ Meatballs Rice Wild
    ## 79                                       Masala Chicken & Adzuki Bean
    ## 80                                       Masala Chicken & Adzuki Bean
    ## 81                                       Masala Chicken & Adzuki Bean
    ## 82                                       Masala Chicken & Adzuki Bean
    ## 83                                       Masala Chicken & Adzuki Bean
    ## 84                                       Masala Chicken & Adzuki Bean
    ## 85                                       Gyro Meat Chicken & Mushroom
    ## 86                                       Gyro Meat Chicken & Mushroom
    ## 87                                       Gyro Meat Chicken & Mushroom
    ## 88                                       Gyro Meat Chicken & Mushroom
    ## 89                                       Gyro Meat Chicken & Mushroom
    ## 90                                       Gyro Meat Chicken & Mushroom
    ## 91                                             Salad Tabbouleh Quinoa
    ## 92                                             Salad Tabbouleh Quinoa
    ## 93                                             Salad Tabbouleh Quinoa
    ## 94                                             Salad Tabbouleh Quinoa
    ## 95                                             Salad Tabbouleh Quinoa
    ## 96                                             Salad Tabbouleh Quinoa
    ## 97                             Mojo Cuban Miatake Mushroom Roast Pork
    ## 98                             Mojo Cuban Miatake Mushroom Roast Pork
    ## 99                             Mojo Cuban Miatake Mushroom Roast Pork
    ## 100                            Mojo Cuban Miatake Mushroom Roast Pork
    ## 101                            Mojo Cuban Miatake Mushroom Roast Pork
    ## 102                            Mojo Cuban Miatake Mushroom Roast Pork
    ## 103                            Mojo Cuban Miatake Mushroom Roast Pork
    ## 104                            Mojo Cuban Miatake Mushroom Roast Pork
    ## 105                            Mojo Cuban Miatake Mushroom Roast Pork
    ## 106                               Black Bean Chicken Fajita Casserole
    ## 107                               Black Bean Chicken Fajita Casserole
    ## 108                               Black Bean Chicken Fajita Casserole
    ## 109                               Black Bean Chicken Fajita Casserole
    ## 110                               Black Bean Chicken Fajita Casserole
    ## 111                               Black Bean Chicken Fajita Casserole
    ## 112                               Black Bean Chicken Fajita Casserole
    ## 113                               Black Bean Chicken Fajita Casserole
    ## 114                               Black Bean Chicken Fajita Casserole
    ## 115                                 Lentil Tomato and Chorizo Sausage
    ## 116                                 Lentil Tomato and Chorizo Sausage
    ## 117                                 Lentil Tomato and Chorizo Sausage
    ## 118                                 Lentil Tomato and Chorizo Sausage
    ## 119                                 Lentil Tomato and Chorizo Sausage
    ## 120                                 Lentil Tomato and Chorizo Sausage
    ## 121                                 Lentil Tomato and Chorizo Sausage
    ## 122                                 Lentil Tomato and Chorizo Sausage
    ## 123                                 Lentil Tomato and Chorizo Sausage
    ## 124                           Southwest Quinoa Chicken Enchilada Bake
    ## 125                           Southwest Quinoa Chicken Enchilada Bake
    ## 126                           Southwest Quinoa Chicken Enchilada Bake
    ## 127                           Southwest Quinoa Chicken Enchilada Bake
    ## 128                           Southwest Quinoa Chicken Enchilada Bake
    ## 129                           Southwest Quinoa Chicken Enchilada Bake
    ## 130                           Southwest Quinoa Chicken Enchilada Bake
    ## 131                           Southwest Quinoa Chicken Enchilada Bake
    ## 132                           Southwest Quinoa Chicken Enchilada Bake
    ## 133                                  Black Bean Pepper Beef Taco Meat
    ## 134                                  Black Bean Pepper Beef Taco Meat
    ## 135                                  Black Bean Pepper Beef Taco Meat
    ## 136                                  Black Bean Pepper Beef Taco Meat
    ## 137                                  Black Bean Pepper Beef Taco Meat
    ## 138                                  Black Bean Pepper Beef Taco Meat
    ## 139                                  Black Bean Pepper Beef Taco Meat
    ## 140                                  Black Bean Pepper Beef Taco Meat
    ## 141                                  Black Bean Pepper Beef Taco Meat
    ## 142                                Enchilada Suizas Wild Rice Chicken
    ## 143                                Enchilada Suizas Wild Rice Chicken
    ## 144                                Enchilada Suizas Wild Rice Chicken
    ## 145                                Enchilada Suizas Wild Rice Chicken
    ## 146                                Enchilada Suizas Wild Rice Chicken
    ## 147                                Enchilada Suizas Wild Rice Chicken
    ## 148                                Enchilada Suizas Wild Rice Chicken
    ## 149                                Enchilada Suizas Wild Rice Chicken
    ## 150                                Enchilada Suizas Wild Rice Chicken
    ## 151                                    Maitake Mushroom Pork Carnitas
    ## 152                                    Maitake Mushroom Pork Carnitas
    ## 153                                    Maitake Mushroom Pork Carnitas
    ## 154                                    Maitake Mushroom Pork Carnitas
    ## 155                                    Maitake Mushroom Pork Carnitas
    ## 156                                    Maitake Mushroom Pork Carnitas
    ## 157                                    Maitake Mushroom Pork Carnitas
    ## 158                                    Maitake Mushroom Pork Carnitas
    ## 159                                    Maitake Mushroom Pork Carnitas
    ## 160                              Adzuki Bean Beef Enchilada Casserole
    ## 161                              Adzuki Bean Beef Enchilada Casserole
    ## 162                              Adzuki Bean Beef Enchilada Casserole
    ## 163                              Adzuki Bean Beef Enchilada Casserole
    ## 164                              Adzuki Bean Beef Enchilada Casserole
    ## 165                              Adzuki Bean Beef Enchilada Casserole
    ## 166                              Adzuki Bean Beef Enchilada Casserole
    ## 167                              Adzuki Bean Beef Enchilada Casserole
    ## 168                              Adzuki Bean Beef Enchilada Casserole
    ## 169                                Chicken Wild Rice Enchiladas Verde
    ## 170                                Chicken Wild Rice Enchiladas Verde
    ## 171                                Chicken Wild Rice Enchiladas Verde
    ## 172                                Chicken Wild Rice Enchiladas Verde
    ## 173                                Chicken Wild Rice Enchiladas Verde
    ## 174                                Chicken Wild Rice Enchiladas Verde
    ## 175                                Chicken Wild Rice Enchiladas Verde
    ## 176                                Chicken Wild Rice Enchiladas Verde
    ## 177                                Chicken Wild Rice Enchiladas Verde
    ## 178           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 179           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 180           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 181           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 182           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 183           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 184           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 185           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 186           Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 187                         Balsamic Roasted Mushrooms and Watercress
    ## 188                         Balsamic Roasted Mushrooms and Watercress
    ## 189                         Balsamic Roasted Mushrooms and Watercress
    ## 190                         Balsamic Roasted Mushrooms and Watercress
    ## 191                         Balsamic Roasted Mushrooms and Watercress
    ## 192                         Balsamic Roasted Mushrooms and Watercress
    ## 193                         Balsamic Roasted Mushrooms and Watercress
    ## 194                         Balsamic Roasted Mushrooms and Watercress
    ## 195                         Balsamic Roasted Mushrooms and Watercress
    ## 196 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 197 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 198 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 199 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 200 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 201 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 202 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 203 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 204 Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 205                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 206                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 207                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 208                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 209                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 210                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 211                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 212                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 213                  Roasted Dijon Watercress Beets Apples and Fennel
    ## 214                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 215                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 216                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 217                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 218                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 219                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 220                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 221                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 222                Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 223                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 224                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 225                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 226                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 227                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 228                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 229                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 230                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 231                Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 232                      Garlic and Onion Watercress Roasted Rutabaga
    ## 233                      Garlic and Onion Watercress Roasted Rutabaga
    ## 234                      Garlic and Onion Watercress Roasted Rutabaga
    ## 235                      Garlic and Onion Watercress Roasted Rutabaga
    ## 236                      Garlic and Onion Watercress Roasted Rutabaga
    ## 237                      Garlic and Onion Watercress Roasted Rutabaga
    ## 238                      Garlic and Onion Watercress Roasted Rutabaga
    ## 239                      Garlic and Onion Watercress Roasted Rutabaga
    ## 240                      Garlic and Onion Watercress Roasted Rutabaga
    ## 241                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 242                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 243                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 244                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 245                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 246                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 247                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 248                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 249                      Cajun Roasted Jicama and Fingerling Potatoes
    ## 250                                          Lentil Beets and Spinach
    ## 251                                          Lentil Beets and Spinach
    ## 252                                          Lentil Beets and Spinach
    ## 253                                          Lentil Beets and Spinach
    ## 254                                          Lentil Beets and Spinach
    ## 255                                          Lentil Beets and Spinach
    ## 256                                          Lentil Beets and Spinach
    ## 257                                          Lentil Beets and Spinach
    ## 258                                          Lentil Beets and Spinach
    ##     substitution_method global_cuisine ingredient_cat inclusion condition_cat
    ## 1            Plant Swap             No      Vegetable        No        Single
    ## 2            Plant Swap             No      Vegetable       Yes        Single
    ## 3            Plant Swap             No      Vegetable       Yes        Single
    ## 4            Plant Swap             No      Vegetable        No        Single
    ## 5            Plant Swap             No      Vegetable       Yes        Single
    ## 6            Plant Swap             No      Vegetable       Yes     Aggregate
    ## 7            Plant Swap             No          Grain        No        Single
    ## 8            Plant Swap             No          Grain       Yes        Single
    ## 9            Plant Swap             No          Grain       Yes        Single
    ## 10           Plant Swap             No          Grain        No        Single
    ## 11           Plant Swap             No          Grain       Yes        Single
    ## 12           Plant Swap             No          Grain       Yes     Aggregate
    ## 13           Plant Swap             No          Grain        No        Single
    ## 14           Plant Swap             No          Grain       Yes        Single
    ## 15           Plant Swap             No          Grain       Yes        Single
    ## 16           Plant Swap             No          Grain        No        Single
    ## 17           Plant Swap             No          Grain       Yes        Single
    ## 18           Plant Swap             No          Grain       Yes     Aggregate
    ## 19           Plant Swap             No       Mushroom        No        Single
    ## 20           Plant Swap             No       Mushroom       Yes        Single
    ## 21           Plant Swap             No       Mushroom       Yes        Single
    ## 22           Plant Swap             No       Mushroom        No        Single
    ## 23           Plant Swap             No       Mushroom       Yes        Single
    ## 24           Plant Swap             No       Mushroom       Yes     Aggregate
    ## 25             Addition            Yes      Vegetable        No        Single
    ## 26             Addition            Yes      Vegetable       Yes        Single
    ## 27             Addition            Yes      Vegetable       Yes        Single
    ## 28             Addition            Yes      Vegetable        No        Single
    ## 29             Addition            Yes      Vegetable       Yes        Single
    ## 30             Addition            Yes      Vegetable       Yes     Aggregate
    ## 31           Plant Swap             No          Grain        No        Single
    ## 32           Plant Swap             No          Grain       Yes        Single
    ## 33           Plant Swap             No          Grain       Yes        Single
    ## 34           Plant Swap             No          Grain        No        Single
    ## 35           Plant Swap             No          Grain       Yes        Single
    ## 36           Plant Swap             No          Grain       Yes     Aggregate
    ## 37             Addition             No      Vegetable        No        Single
    ## 38             Addition             No      Vegetable       Yes        Single
    ## 39             Addition             No      Vegetable       Yes        Single
    ## 40             Addition             No      Vegetable        No        Single
    ## 41             Addition             No      Vegetable       Yes        Single
    ## 42             Addition             No      Vegetable       Yes     Aggregate
    ## 43             Addition             No      Vegetable        No        Single
    ## 44             Addition             No      Vegetable       Yes        Single
    ## 45             Addition             No      Vegetable       Yes        Single
    ## 46             Addition             No      Vegetable        No        Single
    ## 47             Addition             No      Vegetable       Yes        Single
    ## 48             Addition             No      Vegetable       Yes     Aggregate
    ## 49              Blended            Yes       Mushroom        No        Single
    ## 50              Blended            Yes       Mushroom       Yes        Single
    ## 51              Blended            Yes       Mushroom       Yes        Single
    ## 52              Blended            Yes       Mushroom        No        Single
    ## 53              Blended            Yes       Mushroom       Yes        Single
    ## 54              Blended            Yes       Mushroom       Yes     Aggregate
    ## 55           Plant Swap            Yes          Grain        No        Single
    ## 56           Plant Swap            Yes          Grain       Yes        Single
    ## 57           Plant Swap            Yes          Grain       Yes        Single
    ## 58           Plant Swap            Yes          Grain        No        Single
    ## 59           Plant Swap            Yes          Grain       Yes        Single
    ## 60           Plant Swap            Yes          Grain       Yes     Aggregate
    ## 61              Blended            Yes         Legume        No        Single
    ## 62              Blended            Yes         Legume       Yes        Single
    ## 63              Blended            Yes         Legume       Yes        Single
    ## 64              Blended            Yes         Legume        No        Single
    ## 65              Blended            Yes         Legume       Yes        Single
    ## 66              Blended            Yes         Legume       Yes     Aggregate
    ## 67           Plant Swap            Yes          Grain        No        Single
    ## 68           Plant Swap            Yes          Grain       Yes        Single
    ## 69           Plant Swap            Yes          Grain       Yes        Single
    ## 70           Plant Swap            Yes          Grain        No        Single
    ## 71           Plant Swap            Yes          Grain       Yes        Single
    ## 72           Plant Swap            Yes          Grain       Yes     Aggregate
    ## 73              Blended             No          Grain        No        Single
    ## 74              Blended             No          Grain       Yes        Single
    ## 75              Blended             No          Grain       Yes        Single
    ## 76              Blended             No          Grain        No        Single
    ## 77              Blended             No          Grain       Yes        Single
    ## 78              Blended             No          Grain       Yes     Aggregate
    ## 79             Addition            Yes         Legume        No        Single
    ## 80             Addition            Yes         Legume       Yes        Single
    ## 81             Addition            Yes         Legume       Yes        Single
    ## 82             Addition            Yes         Legume        No        Single
    ## 83             Addition            Yes         Legume       Yes        Single
    ## 84             Addition            Yes         Legume       Yes     Aggregate
    ## 85              Blended            Yes       Mushroom        No        Single
    ## 86              Blended            Yes       Mushroom       Yes        Single
    ## 87              Blended            Yes       Mushroom       Yes        Single
    ## 88              Blended            Yes       Mushroom        No        Single
    ## 89              Blended            Yes       Mushroom       Yes        Single
    ## 90              Blended            Yes       Mushroom       Yes     Aggregate
    ## 91             Addition            Yes          Grain        No        Single
    ## 92             Addition            Yes          Grain       Yes        Single
    ## 93             Addition            Yes          Grain       Yes        Single
    ## 94             Addition            Yes          Grain        No        Single
    ## 95             Addition            Yes          Grain       Yes        Single
    ## 96             Addition            Yes          Grain       Yes     Aggregate
    ## 97              Blended             No       Mushroom        No        Single
    ## 98              Blended             No       Mushroom       Yes        Single
    ## 99              Blended             No       Mushroom        No        Single
    ## 100             Blended             No       Mushroom       Yes        Single
    ## 101             Blended             No       Mushroom        No        Single
    ## 102             Blended             No       Mushroom        No        Single
    ## 103             Blended             No       Mushroom        No        Single
    ## 104             Blended             No       Mushroom       Yes     Aggregate
    ## 105             Blended             No       Mushroom       Yes     Aggregate
    ## 106            Addition            Yes         Legume        No        Single
    ## 107            Addition            Yes         Legume       Yes        Single
    ## 108            Addition            Yes         Legume        No        Single
    ## 109            Addition            Yes         Legume       Yes        Single
    ## 110            Addition            Yes         Legume        No        Single
    ## 111            Addition            Yes         Legume        No        Single
    ## 112            Addition            Yes         Legume        No        Single
    ## 113            Addition            Yes         Legume       Yes     Aggregate
    ## 114            Addition            Yes         Legume       Yes     Aggregate
    ## 115             Blended             no         Legume        No        Single
    ## 116             Blended                        Legume       Yes        Single
    ## 117             Blended                        Legume        No        Single
    ## 118             Blended                        Legume       Yes        Single
    ## 119             Blended                        Legume        No        Single
    ## 120             Blended                        Legume        No        Single
    ## 121             Blended                        Legume        No        Single
    ## 122             Blended                        Legume       Yes     Aggregate
    ## 123             Blended                        Legume       Yes     Aggregate
    ## 124            Addition            Yes          Grain        No        Single
    ## 125            Addition            Yes          Grain       Yes        Single
    ## 126            Addition            Yes          Grain        No        Single
    ## 127            Addition            Yes          Grain       Yes        Single
    ## 128            Addition            Yes          Grain        No        Single
    ## 129            Addition            Yes          Grain        No        Single
    ## 130            Addition            Yes          Grain        No        Single
    ## 131            Addition            Yes          Grain       Yes     Aggregate
    ## 132            Addition            Yes          Grain       Yes     Aggregate
    ## 133             Blended            Yes         Legume        No        Single
    ## 134             Blended            Yes         Legume       Yes        Single
    ## 135             Blended            Yes         Legume        No        Single
    ## 136             Blended            Yes         Legume       Yes        Single
    ## 137             Blended            Yes         Legume        No        Single
    ## 138             Blended            Yes         Legume        No        Single
    ## 139             Blended            Yes         Legume        No        Single
    ## 140             Blended            Yes         Legume       Yes     Aggregate
    ## 141             Blended            Yes         Legume       Yes     Aggregate
    ## 142            Addition            Yes          Grain        No        Single
    ## 143            Addition            Yes          Grain       Yes        Single
    ## 144            Addition            Yes          Grain        No        Single
    ## 145            Addition            Yes          Grain       Yes        Single
    ## 146            Addition            Yes          Grain        No        Single
    ## 147            Addition            Yes          Grain        No        Single
    ## 148            Addition            Yes          Grain        No        Single
    ## 149            Addition            Yes          Grain       Yes     Aggregate
    ## 150            Addition            Yes          Grain       Yes     Aggregate
    ## 151             Blended             No       Mushroom        No        Single
    ## 152             Blended             No       Mushroom       Yes        Single
    ## 153             Blended             No       Mushroom        No        Single
    ## 154             Blended             No       Mushroom       Yes        Single
    ## 155             Blended             No       Mushroom        No        Single
    ## 156             Blended             No       Mushroom        No        Single
    ## 157             Blended             No       Mushroom        No        Single
    ## 158             Blended             No       Mushroom       Yes     Aggregate
    ## 159             Blended             No       Mushroom       Yes     Aggregate
    ## 160            Addition            Yes         Legume        No        Single
    ## 161            Addition            Yes         Legume       Yes        Single
    ## 162            Addition            Yes         Legume        No        Single
    ## 163            Addition            Yes         Legume       Yes        Single
    ## 164            Addition            Yes         Legume        No        Single
    ## 165            Addition            Yes         Legume        No        Single
    ## 166            Addition            Yes         Legume        No        Single
    ## 167            Addition            Yes         Legume       Yes     Aggregate
    ## 168            Addition            Yes         Legume       Yes     Aggregate
    ## 169            Addition            Yes          Grain        No        Single
    ## 170            Addition            Yes          Grain       Yes        Single
    ## 171            Addition            Yes          Grain        No        Single
    ## 172            Addition            Yes          Grain       Yes        Single
    ## 173            Addition            Yes          Grain        No        Single
    ## 174            Addition            Yes          Grain        No        Single
    ## 175            Addition            Yes          Grain        No        Single
    ## 176            Addition            Yes          Grain       Yes     Aggregate
    ## 177            Addition            Yes          Grain       Yes     Aggregate
    ## 178            Addition             No      Vegetable        No        Single
    ## 179            Addition             No      Vegetable       Yes        Single
    ## 180            Addition             No      Vegetable        No        Single
    ## 181            Addition             No      Vegetable       Yes        Single
    ## 182            Addition             No      Vegetable        No        Single
    ## 183            Addition             No      Vegetable        No        Single
    ## 184            Addition             No      Vegetable        No        Single
    ## 185            Addition             No      Vegetable       Yes     Aggregate
    ## 186            Addition             No      Vegetable       Yes     Aggregate
    ## 187            Addition             No      Vegetable        No        Single
    ## 188            Addition             No      Vegetable       Yes        Single
    ## 189            Addition             No      Vegetable        No        Single
    ## 190            Addition             No      Vegetable       Yes        Single
    ## 191            Addition             No      Vegetable        No        Single
    ## 192            Addition             No      Vegetable        No        Single
    ## 193            Addition             No      Vegetable        No        Single
    ## 194            Addition             No      Vegetable       Yes     Aggregate
    ## 195            Addition             No      Vegetable       Yes     Aggregate
    ## 196            Addition             No          Grain        No        Single
    ## 197            Addition             No          Grain       Yes        Single
    ## 198            Addition             No          Grain        No        Single
    ## 199            Addition             No          Grain       Yes        Single
    ## 200            Addition             No          Grain        No        Single
    ## 201            Addition             No          Grain        No        Single
    ## 202            Addition             No          Grain        No        Single
    ## 203            Addition             No          Grain       Yes     Aggregate
    ## 204            Addition             No          Grain       Yes     Aggregate
    ## 205            Addition             No      Vegetable        No        Single
    ## 206            Addition             No      Vegetable       Yes        Single
    ## 207            Addition             No      Vegetable        No        Single
    ## 208            Addition             No      Vegetable       Yes        Single
    ## 209            Addition             No      Vegetable        No        Single
    ## 210            Addition             No      Vegetable        No        Single
    ## 211            Addition             No      Vegetable        No        Single
    ## 212            Addition             No      Vegetable       Yes     Aggregate
    ## 213            Addition             No      Vegetable       Yes     Aggregate
    ## 214            Addition             No      Vegetable        No        Single
    ## 215            Addition             No      Vegetable       Yes        Single
    ## 216            Addition             No      Vegetable        No        Single
    ## 217            Addition             No      Vegetable       Yes        Single
    ## 218            Addition             No      Vegetable        No        Single
    ## 219            Addition             No      Vegetable        No        Single
    ## 220            Addition             No      Vegetable        No        Single
    ## 221            Addition             No      Vegetable       Yes     Aggregate
    ## 222            Addition             No      Vegetable       Yes     Aggregate
    ## 223            Addition             No          Grain        No        Single
    ## 224            Addition             No          Grain       Yes        Single
    ## 225            Addition             No          Grain        No        Single
    ## 226            Addition             No          Grain       Yes        Single
    ## 227            Addition             No          Grain        No        Single
    ## 228            Addition             No          Grain        No        Single
    ## 229            Addition             No          Grain        No        Single
    ## 230            Addition             No          Grain       Yes     Aggregate
    ## 231            Addition             No          Grain       Yes     Aggregate
    ## 232            Addition             No      Vegetable        No        Single
    ## 233            Addition             No      Vegetable       Yes        Single
    ## 234            Addition             No      Vegetable        No        Single
    ## 235            Addition             No      Vegetable       Yes        Single
    ## 236            Addition             No      Vegetable        No        Single
    ## 237            Addition             No      Vegetable        No        Single
    ## 238            Addition             No      Vegetable        No        Single
    ## 239            Addition             No      Vegetable       Yes     Aggregate
    ## 240            Addition             No      Vegetable       Yes     Aggregate
    ## 241            Addition             No      Vegetable        No        Single
    ## 242            Addition             No      Vegetable       Yes        Single
    ## 243            Addition             No      Vegetable        No        Single
    ## 244            Addition             No      Vegetable       Yes        Single
    ## 245            Addition             No      Vegetable        No        Single
    ## 246            Addition             No      Vegetable        No        Single
    ## 247            Addition             No      Vegetable        No        Single
    ## 248            Addition             No      Vegetable       Yes     Aggregate
    ## 249            Addition             No      Vegetable       Yes     Aggregate
    ## 250            Addition             No         Legume        No        Single
    ## 251            Addition             No         Legume       Yes        Single
    ## 252            Addition             No         Legume        No        Single
    ## 253            Addition             No         Legume       Yes        Single
    ## 254            Addition             No         Legume        No        Single
    ## 255            Addition             No         Legume        No        Single
    ## 256            Addition             No         Legume        No        Single
    ## 257            Addition             No         Legume       Yes     Aggregate
    ## 258            Addition             No         Legume       Yes     Aggregate
    ##               condition diner_count servings_prepped servings_served
    ## 1               Control        1407              480          480.00
    ## 2          Substitution        1400              192          176.00
    ## 3   Chef Recommendation        1420              320          320.00
    ## 4               Control        1386              240          240.00
    ## 5       Ingredient Card        1082              384          236.00
    ## 6               Control        2793              720          720.00
    ## 7               Control        1407              320          320.00
    ## 8          Substitution        1400              320          320.00
    ## 9   Chef Recommendation        1082              657          365.00
    ## 10              Control        1386              400          400.00
    ## 11      Ingredient Card        1420              480          480.00
    ## 12              Control        2793              720          720.00
    ## 13              Control        1324              500          340.00
    ## 14         Substitution        1452              720          560.00
    ## 15  Chef Recommendation        1326              480          480.00
    ## 16              Control        1598              682          682.00
    ## 17      Ingredient Card        1351              426          386.00
    ## 18              Control        2922             1182         1022.00
    ## 19              Control        1324              512          512.00
    ## 20         Substitution        1452              600          600.00
    ## 21  Chef Recommendation        1326              384          192.00
    ## 22              Control        1598              320          320.00
    ## 23      Ingredient Card        1351              576          247.00
    ## 24              Control        2922              832          832.00
    ## 25              Control        1416              853          853.00
    ## 26         Substitution        1462              400          400.00
    ## 27  Chef Recommendation        1312              960          800.00
    ## 28              Control        1394              293          293.00
    ## 29      Ingredient Card        1284              480          240.00
    ## 30              Control        2810             1146         1146.00
    ## 31              Control        1416              960          850.00
    ## 32         Substitution        1462              720          720.00
    ## 33  Chef Recommendation        1312              800          640.00
    ## 34              Control        1394              640          640.00
    ## 35      Ingredient Card        1284              640          560.00
    ## 36              Control        2810             1600         1490.00
    ## 37              Control         967              480          480.00
    ## 38         Substitution         920              192          192.00
    ## 39  Chef Recommendation         606              512          384.00
    ## 40              Control         896              320          240.00
    ## 41      Ingredient Card         847              160          160.00
    ## 42              Control        1863              800          720.00
    ## 43              Control         967              480          480.00
    ## 44         Substitution         920              360          360.00
    ## 45  Chef Recommendation         606              320          320.00
    ## 46              Control         896              240          120.00
    ## 47      Ingredient Card         847              480          360.00
    ## 48              Control        1863              720          600.00
    ## 49              Control        1407             1000         1000.00
    ## 50         Substitution        1400              640          480.00
    ## 51  Chef Recommendation        1420              680          340.00
    ## 52              Control        1386              900          900.00
    ## 53      Ingredient Card        1082              938          938.00
    ## 54              Control        2793             1900         1900.00
    ## 55              Control        1407              800          680.00
    ## 56         Substitution        1400              373          267.00
    ## 57  Chef Recommendation        1420              533          320.00
    ## 58              Control        1386              853          813.00
    ## 59      Ingredient Card        1082              477          477.00
    ## 60              Control        2793             1653         1493.00
    ## 61              Control        1324              960          800.00
    ## 62         Substitution        1452              800          560.00
    ## 63  Chef Recommendation        1326             1200          640.00
    ## 64              Control        1598             1120          800.00
    ## 65      Ingredient Card        1351              800          640.00
    ## 66              Control        2922             2080         1600.00
    ## 67              Control        1324              640          480.00
    ## 68         Substitution        1452              400          229.00
    ## 69  Chef Recommendation        1326              400          400.00
    ## 70              Control        1598              960          800.00
    ## 71      Ingredient Card        1351              320          320.00
    ## 72              Control        2922             1600         1280.00
    ## 73              Control        1416             1000          800.00
    ## 74         Substitution        1462              880          640.00
    ## 75  Chef Recommendation        1312              800          704.00
    ## 76              Control        1394              720          720.00
    ## 77      Ingredient Card        1284              800          674.00
    ## 78              Control        2810             1720         1520.00
    ## 79              Control        1332              840          480.00
    ## 80         Substitution        1248              900          563.00
    ## 81  Chef Recommendation        1147              600          400.00
    ## 82              Control        1236              693          693.00
    ## 83      Ingredient Card        1246              600          450.00
    ## 84              Control        2568             1533         1173.00
    ## 85              Control         967              768          512.00
    ## 86         Substitution         920              700          583.00
    ## 87  Chef Recommendation         606              500          200.00
    ## 88              Control         896              700          525.00
    ## 89      Ingredient Card         847              640          275.00
    ## 90              Control        1863             1468         1037.00
    ## 91              Control         967              320          320.00
    ## 92         Substitution         920              600          600.00
    ## 93  Chef Recommendation         606              250          125.00
    ## 94              Control         896              250          200.00
    ## 95      Ingredient Card         847              205          205.00
    ## 96              Control        1863              570          520.00
    ## 97      Ingredient Card          NA               NA              NA
    ## 98         Substitution        4397               NA           47.60
    ## 99              Control        3996               NA           69.30
    ## 100 Chef Recommendation        4105               NA           43.86
    ## 101             Control        4057               NA           31.45
    ## 102     Ingredient Card        4109               NA           38.45
    ## 103     Ingredient Card        4117               NA           62.00
    ## 104     Ingredient Card        8226               NA          100.45
    ## 105             Control        8053               NA          100.75
    ## 106     Ingredient Card          NA               NA              NA
    ## 107        Substitution        4397               NA           44.40
    ## 108             Control        3996               NA           19.50
    ## 109 Chef Recommendation        4105               NA           30.00
    ## 110             Control        4057               NA           24.50
    ## 111     Ingredient Card        4109               NA           21.00
    ## 112     Ingredient Card        4117               NA           34.00
    ## 113     Ingredient Card        8226               NA           55.00
    ## 114             Control        8053               NA           44.00
    ## 115     Ingredient Card        3457               NA           25.25
    ## 116        Substitution        3807               NA           11.20
    ## 117             Control        3617               NA           26.80
    ## 118 Chef Recommendation        3867               NA           29.20
    ## 119             Control        3954               NA           50.55
    ## 120     Ingredient Card        3881               NA           40.60
    ## 121     Ingredient Card        3979               NA           20.45
    ## 122     Ingredient Card       11317               NA           86.30
    ## 123             Control        7571               NA           77.35
    ## 124     Ingredient Card        3457               NA           50.05
    ## 125        Substitution        3807               NA           18.60
    ## 126             Control        3617               NA            5.65
    ## 127 Chef Recommendation        3867               NA           19.95
    ## 128             Control        3954               NA           12.65
    ## 129     Ingredient Card        3881               NA           30.15
    ## 130     Ingredient Card        3979               NA           18.40
    ## 131     Ingredient Card       11317               NA           98.60
    ## 132             Control        7571               NA           18.30
    ## 133     Ingredient Card        3524               NA           53.55
    ## 134        Substitution        4483               NA          104.35
    ## 135             Control        3975               NA          207.00
    ## 136 Chef Recommendation        4162               NA          211.75
    ## 137             Control        4372               NA           77.70
    ## 138     Ingredient Card        4111               NA           88.00
    ## 139     Ingredient Card          NA               NA              NA
    ## 140     Ingredient Card        7635               NA          141.55
    ## 141             Control        8347               NA          284.70
    ## 142     Ingredient Card        3524               NA           11.00
    ## 143        Substitution        4483               NA           26.50
    ## 144             Control        3975               NA           26.10
    ## 145 Chef Recommendation        4162               NA           45.15
    ## 146             Control        4372               NA            7.95
    ## 147     Ingredient Card        4111               NA           22.40
    ## 148     Ingredient Card          NA               NA              NA
    ## 149     Ingredient Card        7635               NA           33.40
    ## 150             Control        8347               NA           34.05
    ## 151     Ingredient Card        2699               NA           16.65
    ## 152        Substitution        3840               NA           34.45
    ## 153             Control        3769               NA           89.10
    ## 154 Chef Recommendation        3356               NA           67.40
    ## 155             Control        4008               NA           32.45
    ## 156     Ingredient Card          NA               NA              NA
    ## 157     Ingredient Card        4048               NA           72.25
    ## 158     Ingredient Card        6747               NA           88.90
    ## 159             Control        7777               NA          121.55
    ## 160     Ingredient Card        2699               NA            7.10
    ## 161        Substitution        3840               NA           22.15
    ## 162             Control        3769               NA           18.60
    ## 163 Chef Recommendation        3356               NA           25.32
    ## 164             Control        4008               NA           44.05
    ## 165     Ingredient Card          NA               NA              NA
    ## 166     Ingredient Card        4048               NA           38.90
    ## 167     Ingredient Card        6747               NA           46.00
    ## 168             Control        7777               NA           62.65
    ## 169     Ingredient Card          NA               NA              NA
    ## 170        Substitution          NA               NA              NA
    ## 171             Control        3858               NA           10.10
    ## 172 Chef Recommendation          NA               NA              NA
    ## 173             Control        4128               NA           32.00
    ## 174     Ingredient Card        3927               NA            8.65
    ## 175     Ingredient Card        3909               NA           16.90
    ## 176     Ingredient Card        7836               NA           25.55
    ## 177             Control        7986               NA           42.10
    ## 178     Ingredient Card          NA               NA              NA
    ## 179        Substitution        4397               NA           77.00
    ## 180             Control        3996               NA           35.25
    ## 181 Chef Recommendation        4105               NA           43.40
    ## 182             Control        4057               NA           49.00
    ## 183     Ingredient Card        4109               NA           38.05
    ## 184     Ingredient Card        4117               NA           21.00
    ## 185     Ingredient Card        8226               NA           59.05
    ## 186             Control        8053               NA           84.25
    ## 187     Ingredient Card          NA               NA              NA
    ## 188        Substitution        4397               NA           66.30
    ## 189             Control        3996               NA           30.00
    ## 190 Chef Recommendation        4105               NA           27.60
    ## 191             Control        4057               NA           29.40
    ## 192     Ingredient Card        4109               NA           34.80
    ## 193     Ingredient Card        4117               NA           19.10
    ## 194     Ingredient Card        8226               NA           53.90
    ## 195             Control        8053               NA           59.40
    ## 196     Ingredient Card          NA               NA              NA
    ## 197        Substitution        4397               NA           84.55
    ## 198             Control        3996               NA           19.95
    ## 199 Chef Recommendation        4105               NA           37.35
    ## 200             Control        4057               NA           19.50
    ## 201     Ingredient Card        4109               NA           22.40
    ## 202     Ingredient Card        4117               NA           20.30
    ## 203     Ingredient Card        8226               NA           42.70
    ## 204             Control        8053               NA           39.45
    ## 205     Ingredient Card        3457               NA           29.70
    ## 206        Substitution        3807               NA           25.50
    ## 207             Control        3617               NA           32.50
    ## 208 Chef Recommendation        3867               NA           28.80
    ## 209             Control        3954               NA           37.50
    ## 210     Ingredient Card        3881               NA           31.60
    ## 211     Ingredient Card        3979               NA           23.95
    ## 212     Ingredient Card       11317               NA           85.25
    ## 213             Control        7571               NA           70.00
    ## 214     Ingredient Card        3457               NA           19.20
    ## 215        Substitution        3807               NA           24.20
    ## 216             Control        3617               NA           29.10
    ## 217 Chef Recommendation        3867               NA           16.00
    ## 218             Control        3954               NA           29.70
    ## 219     Ingredient Card        3881               NA           15.90
    ## 220     Ingredient Card        3979               NA           15.25
    ## 221     Ingredient Card       11317               NA           50.35
    ## 222             Control        7571               NA           58.80
    ## 223     Ingredient Card        3457               NA           20.70
    ## 224        Substitution        3807               NA           38.25
    ## 225             Control        3617               NA           13.20
    ## 226 Chef Recommendation        3867               NA           37.50
    ## 227             Control        3954               NA           16.20
    ## 228     Ingredient Card        3881               NA           39.90
    ## 229     Ingredient Card        3979               NA           30.65
    ## 230     Ingredient Card       11317               NA           91.25
    ## 231             Control        7571               NA           29.40
    ## 232     Ingredient Card        3524               NA           13.95
    ## 233        Substitution        4483               NA           16.95
    ## 234             Control        3975               NA           12.20
    ## 235 Chef Recommendation        4162               NA           12.30
    ## 236             Control          NA               NA              NA
    ## 237     Ingredient Card        4111               NA            9.05
    ## 238     Ingredient Card          NA               NA              NA
    ## 239     Ingredient Card        7635               NA           23.00
    ## 240             Control        3975               NA           12.20
    ## 241     Ingredient Card        3524               NA            4.50
    ## 242        Substitution        4483               NA           21.80
    ## 243             Control        3975               NA           31.50
    ## 244 Chef Recommendation        4162               NA           33.25
    ## 245             Control          NA               NA              NA
    ## 246     Ingredient Card        4111               NA           16.50
    ## 247     Ingredient Card          NA               NA              NA
    ## 248     Ingredient Card        7635               NA           21.00
    ## 249             Control        3975               NA           31.50
    ## 250     Ingredient Card        3524               NA           24.90
    ## 251        Substitution        4483               NA           29.50
    ## 252             Control        3975               NA           44.80
    ## 253 Chef Recommendation        4162               NA           25.40
    ## 254             Control          NA               NA              NA
    ## 255     Ingredient Card        4111               NA           15.85
    ## 256     Ingredient Card          NA               NA              NA
    ## 257     Ingredient Card        7635               NA           40.75
    ## 258             Control        3975               NA           44.80
    ##     prop_prepped_served prop_diners_served relative_change_diners_served
    ## 1                1.0000             0.3412                        0.3234
    ## 2                0.9167             0.1257                       -0.5123
    ## 3                1.0000             0.2254                       -0.1258
    ## 4                1.0000             0.1732                       -0.3283
    ## 5                0.6146             0.2181                       -0.1539
    ## 6                1.0000             0.2578                        0.0000
    ## 7                1.0000             0.2274                       -0.1177
    ## 8                1.0000             0.2286                       -0.1133
    ## 9                0.5556             0.3373                        0.3086
    ## 10               1.0000             0.2886                        0.1195
    ## 11               1.0000             0.3380                        0.3113
    ## 12               1.0000             0.2578                        0.0000
    ## 13               0.6800             0.2568                       -0.2658
    ## 14               0.7778             0.3857                        0.1027
    ## 15               1.0000             0.3620                        0.0350
    ## 16               1.0000             0.4268                        0.2202
    ## 17               0.9061             0.2857                       -0.1831
    ## 18               0.8646             0.3498                        0.0000
    ## 19               1.0000             0.3867                        0.3581
    ## 20               1.0000             0.4132                        0.4512
    ## 21               0.5000             0.1448                       -0.4915
    ## 22               1.0000             0.2003                       -0.2967
    ## 23               0.4288             0.1828                       -0.3579
    ## 24               1.0000             0.2847                        0.0000
    ## 25               1.0000             0.6024                        0.4771
    ## 26               1.0000             0.2736                       -0.3291
    ## 27               0.8333             0.6098                        0.4951
    ## 28               1.0000             0.2102                       -0.4846
    ## 29               0.5000             0.1869                       -0.5417
    ## 30               1.0000             0.4078                        0.0000
    ## 31               0.8854             0.6003                        0.1321
    ## 32               1.0000             0.4925                       -0.0712
    ## 33               0.8000             0.4878                       -0.0800
    ## 34               1.0000             0.4591                       -0.1342
    ## 35               0.8750             0.4361                       -0.1775
    ## 36               0.9313             0.5302                        0.0000
    ## 37               1.0000             0.4964                        0.2844
    ## 38               1.0000             0.2087                       -0.4600
    ## 39               0.7500             0.6337                        0.6396
    ## 40               0.7500             0.2679                       -0.3069
    ## 41               1.0000             0.1889                       -0.5112
    ## 42               0.9000             0.3865                        0.0000
    ## 43               1.0000             0.4964                        0.5413
    ## 44               1.0000             0.3913                        0.2150
    ## 45               1.0000             0.5281                        0.6396
    ## 46               0.5000             0.1339                       -0.5842
    ## 47               0.7500             0.4250                        0.3197
    ## 48               0.8333             0.3221                        0.0000
    ## 49               1.0000             0.7107                        0.0448
    ## 50               0.7500             0.3429                       -0.4960
    ## 51               0.5000             0.2394                       -0.6480
    ## 52               1.0000             0.6494                       -0.0455
    ## 53               1.0000             0.8669                        0.2744
    ## 54               1.0000             0.6803                        0.0000
    ## 55               0.8500             0.4833                       -0.0959
    ## 56               0.7158             0.1907                       -0.6432
    ## 57               0.6004             0.2254                       -0.5784
    ## 58               0.9531             0.5866                        0.0973
    ## 59               1.0000             0.4409                       -0.1753
    ## 60               0.9032             0.5346                        0.0000
    ## 61               0.8333             0.6042                        0.1035
    ## 62               0.7000             0.3857                       -0.2957
    ## 63               0.5333             0.4827                       -0.1186
    ## 64               0.7143             0.5006                       -0.0857
    ## 65               0.8000             0.4737                       -0.1349
    ## 66               0.7692             0.5476                        0.0000
    ## 67               0.7500             0.3625                       -0.1724
    ## 68               0.5725             0.1577                       -0.6400
    ## 69               1.0000             0.3017                       -0.3114
    ## 70               0.8333             0.5006                        0.1428
    ## 71               1.0000             0.2369                       -0.4593
    ## 72               0.8000             0.4381                        0.0000
    ## 73               0.8000             0.5650                        0.0445
    ## 74               0.7273             0.4378                       -0.1907
    ## 75               0.8800             0.5366                       -0.0080
    ## 76               1.0000             0.5165                       -0.0452
    ## 77               0.8425             0.5249                       -0.0296
    ## 78               0.8837             0.5409                        0.0000
    ## 79               0.5714             0.3604                       -0.2111
    ## 80               0.6256             0.4511                       -0.0124
    ## 81               0.6667             0.3487                       -0.2365
    ## 82               1.0000             0.5607                        0.2275
    ## 83               0.7500             0.3612                       -0.2093
    ## 84               0.7652             0.4568                        0.0000
    ## 85               0.6667             0.5295                       -0.0488
    ## 86               0.8329             0.6337                        0.1385
    ## 87               0.4000             0.3300                       -0.4071
    ## 88               0.7500             0.5859                        0.0527
    ## 89               0.4297             0.3247                       -0.4167
    ## 90               0.7064             0.5566                        0.0000
    ## 91               1.0000             0.3309                        0.1856
    ## 92               1.0000             0.6522                        1.3365
    ## 93               0.5000             0.2063                       -0.2610
    ## 94               0.8000             0.2232                       -0.2003
    ## 95               1.0000             0.2420                       -0.1329
    ## 96               0.9123             0.2791                        0.0000
    ## 97                   NA                 NA                            NA
    ## 98                   NA             0.0108                       -0.1347
    ## 99                   NA             0.0173                        0.3862
    ## 100                  NA             0.0107                       -0.1460
    ## 101                  NA             0.0078                       -0.3804
    ## 102                  NA             0.0094                       -0.2520
    ## 103                  NA             0.0151                        0.2037
    ## 104                  NA             0.0122                       -0.0239
    ## 105                  NA             0.0125                        0.0000
    ## 106                  NA                 NA                            NA
    ## 107                  NA             0.0101                        0.8481
    ## 108                  NA             0.0049                       -0.1069
    ## 109                  NA             0.0073                        0.3376
    ## 110                  NA             0.0060                        0.1053
    ## 111                  NA             0.0051                       -0.0646
    ## 112                  NA             0.0083                        0.5115
    ## 113                  NA             0.0067                        0.2237
    ## 114                  NA             0.0055                        0.0000
    ## 115                  NA             0.0073                       -0.2851
    ## 116                  NA             0.0029                       -0.7120
    ## 117                  NA             0.0074                       -0.2748
    ## 118                  NA             0.0076                       -0.2609
    ## 119                  NA             0.0128                        0.2513
    ## 120                  NA             0.0105                        0.0239
    ## 121                  NA             0.0051                       -0.4969
    ## 122                  NA             0.0076                       -0.2536
    ## 123                  NA             0.0102                        0.0000
    ## 124                  NA             0.0145                        4.9897
    ## 125                  NA             0.0049                        1.0213
    ## 126                  NA             0.0016                       -0.3537
    ## 127                  NA             0.0052                        1.1344
    ## 128                  NA             0.0032                        0.3236
    ## 129                  NA             0.0078                        2.2140
    ## 130                  NA             0.0046                        0.9131
    ## 131                  NA             0.0087                        2.6045
    ## 132                  NA             0.0024                        0.0000
    ## 133                  NA             0.0152                       -0.5545
    ## 134                  NA             0.0233                       -0.3176
    ## 135                  NA             0.0521                        0.5268
    ## 136                  NA             0.0509                        0.4916
    ## 137                  NA             0.0178                       -0.4789
    ## 138                  NA             0.0214                       -0.3724
    ## 139                  NA                 NA                            NA
    ## 140                  NA             0.0185                       -0.4564
    ## 141                  NA             0.0341                        0.0000
    ## 142                  NA             0.0031                       -0.2348
    ## 143                  NA             0.0059                        0.4491
    ## 144                  NA             0.0066                        0.6096
    ## 145                  NA             0.0108                        1.6593
    ## 146                  NA             0.0018                       -0.5542
    ## 147                  NA             0.0054                        0.3357
    ## 148                  NA                 NA                            NA
    ## 149                  NA             0.0044                        0.0724
    ## 150                  NA             0.0041                        0.0000
    ## 151                  NA             0.0062                       -0.6053
    ## 152                  NA             0.0090                       -0.4260
    ## 153                  NA             0.0236                        0.5125
    ## 154                  NA             0.0201                        0.2850
    ## 155                  NA             0.0081                       -0.4820
    ## 156                  NA                 NA                            NA
    ## 157                  NA             0.0178                        0.1420
    ## 158                  NA             0.0132                       -0.1570
    ## 159                  NA             0.0156                        0.0000
    ## 160                  NA             0.0026                       -0.6735
    ## 161                  NA             0.0058                       -0.2840
    ## 162                  NA             0.0049                       -0.3874
    ## 163                  NA             0.0075                       -0.0634
    ## 164                  NA             0.0110                        0.3643
    ## 165                  NA                 NA                            NA
    ## 166                  NA             0.0096                        0.1929
    ## 167                  NA             0.0068                       -0.1537
    ## 168                  NA             0.0081                        0.0000
    ## 169                  NA                 NA                            NA
    ## 170                  NA                 NA                            NA
    ## 171                  NA             0.0026                       -0.5034
    ## 172                  NA                 NA                            NA
    ## 173                  NA             0.0078                        0.4705
    ## 174                  NA             0.0022                       -0.5822
    ## 175                  NA             0.0043                       -0.1799
    ## 176                  NA             0.0033                       -0.3815
    ## 177                  NA             0.0053                        0.0000
    ## 178                  NA                 NA                            NA
    ## 179                  NA             0.0175                        0.6739
    ## 180                  NA             0.0088                       -0.1568
    ## 181                  NA             0.0106                        0.0106
    ## 182                  NA             0.0121                        0.1545
    ## 183                  NA             0.0093                       -0.1149
    ## 184                  NA             0.0051                       -0.5124
    ## 185                  NA             0.0072                       -0.3139
    ## 186                  NA             0.0105                        0.0000
    ## 187                  NA                 NA                            NA
    ## 188                  NA             0.0151                        1.0442
    ## 189                  NA             0.0075                        0.0178
    ## 190                  NA             0.0067                       -0.0885
    ## 191                  NA             0.0072                       -0.0175
    ## 192                  NA             0.0085                        0.1482
    ## 193                  NA             0.0046                       -0.3710
    ## 194                  NA             0.0066                       -0.1117
    ## 195                  NA             0.0074                        0.0000
    ## 196                  NA                 NA                            NA
    ## 197                  NA             0.0192                        2.9253
    ## 198                  NA             0.0050                        0.0191
    ## 199                  NA             0.0091                        0.8573
    ## 200                  NA             0.0048                       -0.0188
    ## 201                  NA             0.0055                        0.1128
    ## 202                  NA             0.0049                        0.0065
    ## 203                  NA             0.0052                        0.0596
    ## 204                  NA             0.0049                        0.0000
    ## 205                  NA             0.0086                       -0.0708
    ## 206                  NA             0.0067                       -0.2755
    ## 207                  NA             0.0090                       -0.0282
    ## 208                  NA             0.0074                       -0.1945
    ## 209                  NA             0.0095                        0.0258
    ## 210                  NA             0.0081                       -0.1194
    ## 211                  NA             0.0060                       -0.3490
    ## 212                  NA             0.0075                       -0.1853
    ## 213                  NA             0.0092                        0.0000
    ## 214                  NA             0.0056                       -0.2849
    ## 215                  NA             0.0064                       -0.1815
    ## 216                  NA             0.0080                        0.0359
    ## 217                  NA             0.0041                       -0.4673
    ## 218                  NA             0.0075                       -0.0328
    ## 219                  NA             0.0041                       -0.4725
    ## 220                  NA             0.0038                       -0.5065
    ## 221                  NA             0.0044                       -0.4271
    ## 222                  NA             0.0078                        0.0000
    ## 223                  NA             0.0060                        0.5420
    ## 224                  NA             0.0100                        1.5873
    ## 225                  NA             0.0036                       -0.0602
    ## 226                  NA             0.0097                        1.4973
    ## 227                  NA             0.0041                        0.0551
    ## 228                  NA             0.0103                        1.6475
    ## 229                  NA             0.0077                        0.9836
    ## 230                  NA             0.0081                        1.0764
    ## 231                  NA             0.0039                        0.0000
    ## 232                  NA             0.0040                        0.2898
    ## 233                  NA             0.0038                        0.2319
    ## 234                  NA             0.0031                        0.0000
    ## 235                  NA             0.0030                       -0.0371
    ## 236                  NA                 NA                            NA
    ## 237                  NA             0.0022                       -0.2827
    ## 238                  NA                 NA                            NA
    ## 239                  NA             0.0030                       -0.0185
    ## 240                  NA             0.0031                        0.0000
    ## 241                  NA             0.0013                       -0.8389
    ## 242                  NA             0.0049                       -0.3864
    ## 243                  NA             0.0079                        0.0000
    ## 244                  NA             0.0080                        0.0081
    ## 245                  NA                 NA                            NA
    ## 246                  NA             0.0040                       -0.4935
    ## 247                  NA                 NA                            NA
    ## 248                  NA             0.0028                       -0.6529
    ## 249                  NA             0.0079                        0.0000
    ## 250                  NA             0.0071                       -0.3731
    ## 251                  NA             0.0066                       -0.4161
    ## 252                  NA             0.0113                        0.0000
    ## 253                  NA             0.0061                       -0.4585
    ## 254                  NA                 NA                            NA
    ## 255                  NA             0.0039                       -0.6579
    ## 256                  NA                 NA                            NA
    ## 257                  NA             0.0053                       -0.5264
    ## 258                  NA             0.0113                        0.0000
    ##     effect_direction
    ## 1                  1
    ## 2                  0
    ## 3                  0
    ## 4                  0
    ## 5                  0
    ## 6                  0
    ## 7                  0
    ## 8                  0
    ## 9                  1
    ## 10                 1
    ## 11                 1
    ## 12                 0
    ## 13                 0
    ## 14                 1
    ## 15                 1
    ## 16                 1
    ## 17                 0
    ## 18                 0
    ## 19                 1
    ## 20                 1
    ## 21                 0
    ## 22                 0
    ## 23                 0
    ## 24                 0
    ## 25                 1
    ## 26                 0
    ## 27                 1
    ## 28                 0
    ## 29                 0
    ## 30                 0
    ## 31                 1
    ## 32                 0
    ## 33                 0
    ## 34                 0
    ## 35                 0
    ## 36                 0
    ## 37                 1
    ## 38                 0
    ## 39                 1
    ## 40                 0
    ## 41                 0
    ## 42                 0
    ## 43                 1
    ## 44                 1
    ## 45                 1
    ## 46                 0
    ## 47                 1
    ## 48                 0
    ## 49                 1
    ## 50                 0
    ## 51                 0
    ## 52                 0
    ## 53                 1
    ## 54                 0
    ## 55                 0
    ## 56                 0
    ## 57                 0
    ## 58                 1
    ## 59                 0
    ## 60                 0
    ## 61                 1
    ## 62                 0
    ## 63                 0
    ## 64                 0
    ## 65                 0
    ## 66                 0
    ## 67                 0
    ## 68                 0
    ## 69                 0
    ## 70                 1
    ## 71                 0
    ## 72                 0
    ## 73                 1
    ## 74                 0
    ## 75                 0
    ## 76                 0
    ## 77                 0
    ## 78                 0
    ## 79                 0
    ## 80                 0
    ## 81                 0
    ## 82                 1
    ## 83                 0
    ## 84                 0
    ## 85                 0
    ## 86                 1
    ## 87                 0
    ## 88                 1
    ## 89                 0
    ## 90                 0
    ## 91                 1
    ## 92                 1
    ## 93                 0
    ## 94                 0
    ## 95                 0
    ## 96                 0
    ## 97                NA
    ## 98                 0
    ## 99                 1
    ## 100                0
    ## 101                0
    ## 102                0
    ## 103                1
    ## 104                0
    ## 105                0
    ## 106               NA
    ## 107                1
    ## 108                0
    ## 109                1
    ## 110                1
    ## 111                0
    ## 112                1
    ## 113                1
    ## 114                0
    ## 115                0
    ## 116                0
    ## 117                0
    ## 118                0
    ## 119                1
    ## 120                1
    ## 121                0
    ## 122                0
    ## 123                0
    ## 124                1
    ## 125                1
    ## 126                0
    ## 127                1
    ## 128                1
    ## 129                1
    ## 130                1
    ## 131                1
    ## 132                0
    ## 133                0
    ## 134                0
    ## 135                1
    ## 136                1
    ## 137                0
    ## 138                0
    ## 139               NA
    ## 140                0
    ## 141                0
    ## 142                0
    ## 143                1
    ## 144                1
    ## 145                1
    ## 146                0
    ## 147                1
    ## 148               NA
    ## 149                1
    ## 150                0
    ## 151                0
    ## 152                0
    ## 153                1
    ## 154                1
    ## 155                0
    ## 156               NA
    ## 157                1
    ## 158                0
    ## 159                0
    ## 160                0
    ## 161                0
    ## 162                0
    ## 163                0
    ## 164                1
    ## 165               NA
    ## 166                1
    ## 167                0
    ## 168                0
    ## 169               NA
    ## 170               NA
    ## 171                0
    ## 172               NA
    ## 173                1
    ## 174                0
    ## 175                0
    ## 176                0
    ## 177                0
    ## 178               NA
    ## 179                1
    ## 180                0
    ## 181                1
    ## 182                1
    ## 183                0
    ## 184                0
    ## 185                0
    ## 186                0
    ## 187               NA
    ## 188                1
    ## 189                1
    ## 190                0
    ## 191                0
    ## 192                1
    ## 193                0
    ## 194                0
    ## 195                0
    ## 196               NA
    ## 197                1
    ## 198                1
    ## 199                1
    ## 200                0
    ## 201                1
    ## 202                1
    ## 203                1
    ## 204                0
    ## 205                0
    ## 206                0
    ## 207                0
    ## 208                0
    ## 209                1
    ## 210                0
    ## 211                0
    ## 212                0
    ## 213                0
    ## 214                0
    ## 215                0
    ## 216                1
    ## 217                0
    ## 218                0
    ## 219                0
    ## 220                0
    ## 221                0
    ## 222                0
    ## 223                1
    ## 224                1
    ## 225                0
    ## 226                1
    ## 227                1
    ## 228                1
    ## 229                1
    ## 230                1
    ## 231                0
    ## 232                1
    ## 233                1
    ## 234                0
    ## 235                0
    ## 236               NA
    ## 237                0
    ## 238               NA
    ## 239                0
    ## 240                0
    ## 241                0
    ## 242                0
    ## 243                0
    ## 244                1
    ## 245               NA
    ## 246                0
    ## 247               NA
    ## 248                0
    ## 249                0
    ## 250                0
    ## 251                0
    ## 252                0
    ## 253                0
    ## 254               NA
    ## 255                0
    ## 256               NA
    ## 257                0
    ## 258                0

``` r
dd_data %>% drop_na(effect_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  group_by(condition) %>%
  summarise(sum(effect_direction),n())
```

    ## # A tibble: 3 × 3
    ##   condition           `sum(effect_direction)` `n()`
    ##   <chr>                                 <int> <int>
    ## 1 Chef Recommendation                      14    33
    ## 2 Ingredient Card                           8    34
    ## 3 Substitution                             13    33

``` r
dd_data %>% drop_na(effect_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  group_by(ingredient_cat) %>%
  summarise(sum(effect_direction),n())
```

    ## # A tibble: 4 × 3
    ##   ingredient_cat `sum(effect_direction)` `n()`
    ##   <chr>                            <int> <int>
    ## 1 Grain                               17    34
    ## 2 Legume                               4    21
    ## 3 Mushroom                             4    15
    ## 4 Vegetable                           10    30

``` r
dd_data %>% drop_na(effect_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  group_by(global_cuisine) %>%
  summarise(sum(effect_direction),n())
```

    ## # A tibble: 3 × 3
    ##   global_cuisine `sum(effect_direction)` `n()`
    ##   <chr>                            <int> <int>
    ## 1 ""                                   0     3
    ## 2 "No"                                21    57
    ## 3 "Yes"                               14    40

``` r
dd_data %>% drop_na(effect_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  group_by(substitution_method) %>%
  summarise(sum(effect_direction),n())
```

    ## # A tibble: 3 × 3
    ##   substitution_method `sum(effect_direction)` `n()`
    ##   <chr>                                 <int> <int>
    ## 1 Addition                                 26    55
    ## 2 Blended                                   4    24
    ## 3 Plant Swap                                5    21

``` r
dd_data %>% drop_na(effect_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  arrange(desc(relative_change_diners_served))
```

    ##         site                                     control_dish
    ## 1   Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 2   Maryland                         Southwest Enchilada Bake
    ## 3   Maryland                                 Enchilada Suizas
    ## 4   Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 5   Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 6   Michigan                                  Salad Tabbouleh
    ## 7   Maryland                         Southwest Enchilada Bake
    ## 8   Maryland  Brick Oven Roasted Basil Parmesan Roma Tomatoes
    ## 9   Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 10  Maryland                         Southwest Enchilada Bake
    ## 11  Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 12  Maryland                         Chicken Fajita Casserole
    ## 13  Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 14  Michigan                                Sauce Chimichurri
    ## 15  Michigan                               Cilantro Lime Slaw
    ## 16  Michigan                               Slaw Sesame Ginger
    ## 17  Maryland                            Ground Beef Taco Meat
    ## 18  Michigan                                   Gravy Mushroom
    ## 19  Maryland                                 Enchilada Suizas
    ## 20  Maryland                         Chicken Fajita Casserole
    ## 21  Michigan                               Cilantro Lime Slaw
    ## 22  Michigan                                       Rice Pilaf
    ## 23  Michigan                                       Rice Pilaf
    ## 24  Maryland                                    Pork Carnitas
    ## 25  Michigan                                    Fajita Shrimp
    ## 26  Maryland                Garlic and Onion Roasted Rutabaga
    ## 27  Maryland                         Chicken Fajita Casserole
    ## 28  Michigan                               Cilantro Lime Slaw
    ## 29  Michigan                          Chicken Thigh Gyro Meat
    ## 30  Michigan                               Rice Lemon Parsley
    ## 31  Maryland                                 Enchilada Suizas
    ## 32  Maryland        Greek Baked Swai with Tomatoes and Onions
    ## 33  Michigan                               Rice Lemon Parsley
    ## 34  Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 35  Maryland                Cajun Roasted Fingerling Potatoes
    ## 36  Michigan                         Penne Baked W/ Meatballs
    ## 37  Michigan                       Chicken Thigh Tikka Masala
    ## 38  Maryland                Garlic and Onion Roasted Rutabaga
    ## 39  Maryland                            Mojo Cuban Roast Pork
    ## 40  Michigan                         Penne Baked W/ Meatballs
    ## 41  Maryland                Garlic and Onion Roasted Rutabaga
    ## 42  Maryland                  Ground Beef Enchilada Casserole
    ## 43  Michigan                                Rice Medium Grain
    ## 44  Michigan                                Rice Medium Grain
    ## 45  Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 46  Maryland           Balsamic Roasted Mushrooms and Spinach
    ## 47  Michigan                                       Rice Pilaf
    ## 48  Michigan                      Beef Cubes Taco Shredded BU
    ## 49  Michigan                                      Sauce Pesto
    ## 50  Michigan                                  Salad Tabbouleh
    ## 51  Maryland                            Mojo Cuban Roast Pork
    ## 52  Michigan                      Beef Cubes Taco Shredded BU
    ## 53  Maryland                            Mojo Cuban Roast Pork
    ## 54  Maryland                  Ground Beef Enchilada Casserole
    ## 55  Michigan                                      Sauce Pesto
    ## 56  Maryland                                    Pork Carnitas
    ## 57  Michigan                         Rice White Lime Cilantro
    ## 58  Michigan                                Rice Medium Grain
    ## 59  Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 60  Michigan                               Rice Lemon Parsley
    ## 61  Maryland            Roasted Dijon Beets Apples and Fennel
    ## 62  Michigan                         Penne Baked W/ Meatballs
    ## 63  Maryland            Roasted Dijon Beets Apples and Fennel
    ## 64  Michigan                       Chicken Thigh Tikka Masala
    ## 65  Michigan                       Chicken Thigh Tikka Masala
    ## 66  Maryland                                  Chorizo Sausage
    ## 67  Maryland                                  Chorizo Sausage
    ## 68  Michigan                                  Salad Tabbouleh
    ## 69  Maryland            Roasted Dijon Beets Apples and Fennel
    ## 70  Maryland                  Ground Beef Enchilada Casserole
    ## 71  Michigan                      Beef Cubes Taco Shredded BU
    ## 72  Michigan                               Rice Mexican Salsa
    ## 73  Maryland Parmesan Roasted Yukon Potatoes with Fresh Herbs
    ## 74  Maryland                            Ground Beef Taco Meat
    ## 75  Michigan                               Slaw Sesame Ginger
    ## 76  Michigan                                   Gravy Mushroom
    ## 77  Maryland                         Chicken Enchiladas Verde
    ## 78  Maryland                Cajun Roasted Fingerling Potatoes
    ## 79  Michigan                          Chicken Thigh Gyro Meat
    ## 80  Maryland                        Roasted Beets and Spinach
    ## 81  Michigan                          Chicken Thigh Gyro Meat
    ## 82  Maryland                                    Pork Carnitas
    ## 83  Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 84  Maryland                            Ground Beef Taco Meat
    ## 85  Maryland                        Roasted Beets and Spinach
    ## 86  Michigan                               Rice Mexican Salsa
    ## 87  Michigan                                Sauce Chimichurri
    ## 88  Maryland          Rosemary Onion Roasted Button Mushrooms
    ## 89  Michigan                                   Gravy Mushroom
    ## 90  Michigan                                    Fajita Shrimp
    ## 91  Michigan                                Sauce Chimichurri
    ## 92  Michigan                                      Sauce Pesto
    ## 93  Maryland                        Roasted Beets and Spinach
    ## 94  Michigan                               Slaw Sesame Ginger
    ## 95  Michigan                         Rice White Lime Cilantro
    ## 96  Michigan                               Rice Mexican Salsa
    ## 97  Michigan                         Rice White Lime Cilantro
    ## 98  Michigan                                    Fajita Shrimp
    ## 99  Maryland                Cajun Roasted Fingerling Potatoes
    ## 100 Maryland                                  Chorizo Sausage
    ##                                                     intervention_dish
    ## 1   Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 2                             Southwest Quinoa Chicken Enchilada Bake
    ## 3                                  Enchilada Suizas Wild Rice Chicken
    ## 4                  Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 5                  Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 6                                              Salad Tabbouleh Quinoa
    ## 7                             Southwest Quinoa Chicken Enchilada Bake
    ## 8                  Basil Parmesan Wild Rice and Roasted Roma Tomatoes
    ## 9                           Balsamic Roasted Mushrooms and Watercress
    ## 10                            Southwest Quinoa Chicken Enchilada Bake
    ## 11  Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 12                                Black Bean Chicken Fajita Casserole
    ## 13            Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 14                                       Sauce Chimichurri Watercress
    ## 15                                          Slaw Cilantro Lime Jicama
    ## 16                                          Slaw Ginger Sesame Jicama
    ## 17                                   Black Bean Pepper Beef Taco Meat
    ## 18                                             Gravy Maitake Mushroom
    ## 19                                 Enchilada Suizas Wild Rice Chicken
    ## 20                                Black Bean Chicken Fajita Casserole
    ## 21                                          Slaw Cilantro Lime Jicama
    ## 22                                                       Salad Quinoa
    ## 23                                                       Salad Quinoa
    ## 24                                     Maitake Mushroom Pork Carnitas
    ## 25                                     Fajita Filling Shrimp Mushroom
    ## 26                       Garlic and Onion Watercress Roasted Rutabaga
    ## 27                                Black Bean Chicken Fajita Casserole
    ## 28                                          Slaw Cilantro Lime Jicama
    ## 29                                       Gyro Meat Chicken & Mushroom
    ## 30                                                    Rice Wild Pilaf
    ## 31                                 Enchilada Suizas Wild Rice Chicken
    ## 32  Brick Oven Roasted Balsamic Glaze Mozzarella Quinoa Roma Tomatoes
    ## 33                                                    Rice Wild Pilaf
    ## 34            Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 35                       Cajun Roasted Jicama and Fingerling Potatoes
    ## 36                                       Penne W/ Meatballs Rice Wild
    ## 37                                       Masala Chicken & Adzuki Bean
    ## 38                       Garlic and Onion Watercress Roasted Rutabaga
    ## 39                             Mojo Cuban Miatake Mushroom Roast Pork
    ## 40                                       Penne W/ Meatballs Rice Wild
    ## 41                       Garlic and Onion Watercress Roasted Rutabaga
    ## 42                               Adzuki Bean Beef Enchilada Casserole
    ## 43                                                          SF Quinoa
    ## 44                                                          SF Quinoa
    ## 45                          Balsamic Roasted Mushrooms and Watercress
    ## 46                          Balsamic Roasted Mushrooms and Watercress
    ## 47                                                       Salad Quinoa
    ## 48                                               Taco Beef Black Bean
    ## 49                                             Sauce Watercress Pesto
    ## 50                                             Salad Tabbouleh Quinoa
    ## 51                             Mojo Cuban Miatake Mushroom Roast Pork
    ## 52                                               Taco Beef Black Bean
    ## 53                             Mojo Cuban Miatake Mushroom Roast Pork
    ## 54                               Adzuki Bean Beef Enchilada Casserole
    ## 55                                             Sauce Watercress Pesto
    ## 56                                     Maitake Mushroom Pork Carnitas
    ## 57                                               Quinoa Cilantro Lime
    ## 58                                                          SF Quinoa
    ## 59                 Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 60                                                    Rice Wild Pilaf
    ## 61                   Roasted Dijon Watercress Beets Apples and Fennel
    ## 62                                       Penne W/ Meatballs Rice Wild
    ## 63                   Roasted Dijon Watercress Beets Apples and Fennel
    ## 64                                       Masala Chicken & Adzuki Bean
    ## 65                                       Masala Chicken & Adzuki Bean
    ## 66                                  Lentil Tomato and Chorizo Sausage
    ## 67                                  Lentil Tomato and Chorizo Sausage
    ## 68                                             Salad Tabbouleh Quinoa
    ## 69                   Roasted Dijon Watercress Beets Apples and Fennel
    ## 70                               Adzuki Bean Beef Enchilada Casserole
    ## 71                                               Taco Beef Black Bean
    ## 72                                               Quinoa Mexican Salsa
    ## 73            Parmesan Roasted Yukon Potatoes Jicima with Fresh Herbs
    ## 74                                   Black Bean Pepper Beef Taco Meat
    ## 75                                          Slaw Ginger Sesame Jicama
    ## 76                                             Gravy Maitake Mushroom
    ## 77                                 Chicken Wild Rice Enchiladas Verde
    ## 78                       Cajun Roasted Jicama and Fingerling Potatoes
    ## 79                                       Gyro Meat Chicken & Mushroom
    ## 80                                           Lentil Beets and Spinach
    ## 81                                       Gyro Meat Chicken & Mushroom
    ## 82                                     Maitake Mushroom Pork Carnitas
    ## 83                 Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 84                                   Black Bean Pepper Beef Taco Meat
    ## 85                                           Lentil Beets and Spinach
    ## 86                                               Quinoa Mexican Salsa
    ## 87                                       Sauce Chimichurri Watercress
    ## 88                 Rosemary Onion Roasted Jicama and Button Mushrooms
    ## 89                                             Gravy Maitake Mushroom
    ## 90                                     Fajita Filling Shrimp Mushroom
    ## 91                                       Sauce Chimichurri Watercress
    ## 92                                             Sauce Watercress Pesto
    ## 93                                           Lentil Beets and Spinach
    ## 94                                          Slaw Ginger Sesame Jicama
    ## 95                                               Quinoa Cilantro Lime
    ## 96                                               Quinoa Mexican Salsa
    ## 97                                               Quinoa Cilantro Lime
    ## 98                                     Fajita Filling Shrimp Mushroom
    ## 99                       Cajun Roasted Jicama and Fingerling Potatoes
    ## 100                                 Lentil Tomato and Chorizo Sausage
    ##     substitution_method global_cuisine ingredient_cat inclusion condition_cat
    ## 1              Addition             No          Grain       Yes        Single
    ## 2              Addition            Yes          Grain       Yes     Aggregate
    ## 3              Addition            Yes          Grain       Yes        Single
    ## 4              Addition             No          Grain       Yes        Single
    ## 5              Addition             No          Grain       Yes        Single
    ## 6              Addition            Yes          Grain       Yes        Single
    ## 7              Addition            Yes          Grain       Yes        Single
    ## 8              Addition             No          Grain       Yes     Aggregate
    ## 9              Addition             No      Vegetable       Yes        Single
    ## 10             Addition            Yes          Grain       Yes        Single
    ## 11             Addition             No          Grain       Yes        Single
    ## 12             Addition            Yes         Legume       Yes        Single
    ## 13             Addition             No      Vegetable       Yes        Single
    ## 14             Addition             No      Vegetable       Yes        Single
    ## 15             Addition             No      Vegetable       Yes        Single
    ## 16             Addition            Yes      Vegetable       Yes        Single
    ## 17              Blended            Yes         Legume       Yes        Single
    ## 18           Plant Swap             No       Mushroom       Yes        Single
    ## 19             Addition            Yes          Grain       Yes        Single
    ## 20             Addition            Yes         Legume       Yes        Single
    ## 21             Addition             No      Vegetable       Yes        Single
    ## 22           Plant Swap             No          Grain       Yes        Single
    ## 23           Plant Swap             No          Grain       Yes        Single
    ## 24              Blended             No       Mushroom       Yes        Single
    ## 25              Blended            Yes       Mushroom       Yes        Single
    ## 26             Addition             No      Vegetable       Yes        Single
    ## 27             Addition            Yes         Legume       Yes     Aggregate
    ## 28             Addition             No      Vegetable       Yes        Single
    ## 29              Blended            Yes       Mushroom       Yes        Single
    ## 30           Plant Swap             No          Grain       Yes        Single
    ## 31             Addition            Yes          Grain       Yes     Aggregate
    ## 32             Addition             No          Grain       Yes     Aggregate
    ## 33           Plant Swap             No          Grain       Yes        Single
    ## 34             Addition             No      Vegetable       Yes        Single
    ## 35             Addition             No      Vegetable       Yes        Single
    ## 36              Blended             No          Grain       Yes        Single
    ## 37             Addition            Yes         Legume       Yes        Single
    ## 38             Addition             No      Vegetable       Yes     Aggregate
    ## 39              Blended             No       Mushroom       Yes     Aggregate
    ## 40              Blended             No          Grain       Yes        Single
    ## 41             Addition             No      Vegetable       Yes        Single
    ## 42             Addition            Yes         Legume       Yes        Single
    ## 43           Plant Swap             No          Grain       Yes        Single
    ## 44           Plant Swap             No          Grain       Yes        Single
    ## 45             Addition             No      Vegetable       Yes        Single
    ## 46             Addition             No      Vegetable       Yes     Aggregate
    ## 47           Plant Swap             No          Grain       Yes        Single
    ## 48              Blended            Yes         Legume       Yes        Single
    ## 49           Plant Swap             No      Vegetable       Yes        Single
    ## 50             Addition            Yes          Grain       Yes        Single
    ## 51              Blended             No       Mushroom       Yes        Single
    ## 52              Blended            Yes         Legume       Yes        Single
    ## 53              Blended             No       Mushroom       Yes        Single
    ## 54             Addition            Yes         Legume       Yes     Aggregate
    ## 55           Plant Swap             No      Vegetable       Yes        Single
    ## 56              Blended             No       Mushroom       Yes     Aggregate
    ## 57           Plant Swap            Yes          Grain       Yes        Single
    ## 58           Plant Swap             No          Grain       Yes        Single
    ## 59             Addition             No      Vegetable       Yes        Single
    ## 60           Plant Swap             No          Grain       Yes        Single
    ## 61             Addition             No      Vegetable       Yes     Aggregate
    ## 62              Blended             No          Grain       Yes        Single
    ## 63             Addition             No      Vegetable       Yes        Single
    ## 64             Addition            Yes         Legume       Yes        Single
    ## 65             Addition            Yes         Legume       Yes        Single
    ## 66              Blended                        Legume       Yes     Aggregate
    ## 67              Blended                        Legume       Yes        Single
    ## 68             Addition            Yes          Grain       Yes        Single
    ## 69             Addition             No      Vegetable       Yes        Single
    ## 70             Addition            Yes         Legume       Yes        Single
    ## 71              Blended            Yes         Legume       Yes        Single
    ## 72           Plant Swap            Yes          Grain       Yes        Single
    ## 73             Addition             No      Vegetable       Yes     Aggregate
    ## 74              Blended            Yes         Legume       Yes        Single
    ## 75             Addition            Yes      Vegetable       Yes        Single
    ## 76           Plant Swap             No       Mushroom       Yes        Single
    ## 77             Addition            Yes          Grain       Yes     Aggregate
    ## 78             Addition             No      Vegetable       Yes        Single
    ## 79              Blended            Yes       Mushroom       Yes        Single
    ## 80             Addition             No         Legume       Yes        Single
    ## 81              Blended            Yes       Mushroom       Yes        Single
    ## 82              Blended             No       Mushroom       Yes        Single
    ## 83             Addition             No      Vegetable       Yes     Aggregate
    ## 84              Blended            Yes         Legume       Yes     Aggregate
    ## 85             Addition             No         Legume       Yes        Single
    ## 86           Plant Swap            Yes          Grain       Yes        Single
    ## 87             Addition             No      Vegetable       Yes        Single
    ## 88             Addition             No      Vegetable       Yes        Single
    ## 89           Plant Swap             No       Mushroom       Yes        Single
    ## 90              Blended            Yes       Mushroom       Yes        Single
    ## 91             Addition             No      Vegetable       Yes        Single
    ## 92           Plant Swap             No      Vegetable       Yes        Single
    ## 93             Addition             No         Legume       Yes     Aggregate
    ## 94             Addition            Yes      Vegetable       Yes        Single
    ## 95           Plant Swap            Yes          Grain       Yes        Single
    ## 96           Plant Swap            Yes          Grain       Yes        Single
    ## 97           Plant Swap            Yes          Grain       Yes        Single
    ## 98              Blended            Yes       Mushroom       Yes        Single
    ## 99             Addition             No      Vegetable       Yes     Aggregate
    ## 100             Blended                        Legume       Yes        Single
    ##               condition diner_count servings_prepped servings_served
    ## 1          Substitution        4397               NA           84.55
    ## 2       Ingredient Card       11317               NA           98.60
    ## 3   Chef Recommendation        4162               NA           45.15
    ## 4          Substitution        3807               NA           38.25
    ## 5   Chef Recommendation        3867               NA           37.50
    ## 6          Substitution         920              600          600.00
    ## 7   Chef Recommendation        3867               NA           19.95
    ## 8       Ingredient Card       11317               NA           91.25
    ## 9          Substitution        4397               NA           66.30
    ## 10         Substitution        3807               NA           18.60
    ## 11  Chef Recommendation        4105               NA           37.35
    ## 12         Substitution        4397               NA           44.40
    ## 13         Substitution        4397               NA           77.00
    ## 14  Chef Recommendation         606              512          384.00
    ## 15  Chef Recommendation         606              320          320.00
    ## 16  Chef Recommendation        1312              960          800.00
    ## 17  Chef Recommendation        4162               NA          211.75
    ## 18         Substitution        1452              600          600.00
    ## 19         Substitution        4483               NA           26.50
    ## 20  Chef Recommendation        4105               NA           30.00
    ## 21      Ingredient Card         847              480          360.00
    ## 22      Ingredient Card        1420              480          480.00
    ## 23  Chef Recommendation        1082              657          365.00
    ## 24  Chef Recommendation        3356               NA           67.40
    ## 25      Ingredient Card        1082              938          938.00
    ## 26         Substitution        4483               NA           16.95
    ## 27      Ingredient Card        8226               NA           55.00
    ## 28         Substitution         920              360          360.00
    ## 29         Substitution         920              700          583.00
    ## 30         Substitution        1452              720          560.00
    ## 31      Ingredient Card        7635               NA           33.40
    ## 32      Ingredient Card        8226               NA           42.70
    ## 33  Chef Recommendation        1326              480          480.00
    ## 34  Chef Recommendation        4105               NA           43.40
    ## 35  Chef Recommendation        4162               NA           33.25
    ## 36  Chef Recommendation        1312              800          704.00
    ## 37         Substitution        1248              900          563.00
    ## 38      Ingredient Card        7635               NA           23.00
    ## 39      Ingredient Card        8226               NA          100.45
    ## 40      Ingredient Card        1284              800          674.00
    ## 41  Chef Recommendation        4162               NA           12.30
    ## 42  Chef Recommendation        3356               NA           25.32
    ## 43         Substitution        1462              720          720.00
    ## 44  Chef Recommendation        1312              800          640.00
    ## 45  Chef Recommendation        4105               NA           27.60
    ## 46      Ingredient Card        8226               NA           53.90
    ## 47         Substitution        1400              320          320.00
    ## 48  Chef Recommendation        1326             1200          640.00
    ## 49  Chef Recommendation        1420              320          320.00
    ## 50      Ingredient Card         847              205          205.00
    ## 51         Substitution        4397               NA           47.60
    ## 52      Ingredient Card        1351              800          640.00
    ## 53  Chef Recommendation        4105               NA           43.86
    ## 54      Ingredient Card        6747               NA           46.00
    ## 55      Ingredient Card        1082              384          236.00
    ## 56      Ingredient Card        6747               NA           88.90
    ## 57      Ingredient Card        1082              477          477.00
    ## 58      Ingredient Card        1284              640          560.00
    ## 59         Substitution        3807               NA           24.20
    ## 60      Ingredient Card        1351              426          386.00
    ## 61      Ingredient Card       11317               NA           85.25
    ## 62         Substitution        1462              880          640.00
    ## 63  Chef Recommendation        3867               NA           28.80
    ## 64      Ingredient Card        1246              600          450.00
    ## 65  Chef Recommendation        1147              600          400.00
    ## 66      Ingredient Card       11317               NA           86.30
    ## 67  Chef Recommendation        3867               NA           29.20
    ## 68  Chef Recommendation         606              250          125.00
    ## 69         Substitution        3807               NA           25.50
    ## 70         Substitution        3840               NA           22.15
    ## 71         Substitution        1452              800          560.00
    ## 72  Chef Recommendation        1326              400          400.00
    ## 73      Ingredient Card        8226               NA           59.05
    ## 74         Substitution        4483               NA          104.35
    ## 75         Substitution        1462              400          400.00
    ## 76      Ingredient Card        1351              576          247.00
    ## 77      Ingredient Card        7836               NA           25.55
    ## 78         Substitution        4483               NA           21.80
    ## 79  Chef Recommendation         606              500          200.00
    ## 80         Substitution        4483               NA           29.50
    ## 81      Ingredient Card         847              640          275.00
    ## 82         Substitution        3840               NA           34.45
    ## 83      Ingredient Card       11317               NA           50.35
    ## 84      Ingredient Card        7635               NA          141.55
    ## 85  Chef Recommendation        4162               NA           25.40
    ## 86      Ingredient Card        1351              320          320.00
    ## 87         Substitution         920              192          192.00
    ## 88  Chef Recommendation        3867               NA           16.00
    ## 89  Chef Recommendation        1326              384          192.00
    ## 90         Substitution        1400              640          480.00
    ## 91      Ingredient Card         847              160          160.00
    ## 92         Substitution        1400              192          176.00
    ## 93      Ingredient Card        7635               NA           40.75
    ## 94      Ingredient Card        1284              480          240.00
    ## 95  Chef Recommendation        1420              533          320.00
    ## 96         Substitution        1452              400          229.00
    ## 97         Substitution        1400              373          267.00
    ## 98  Chef Recommendation        1420              680          340.00
    ## 99      Ingredient Card        7635               NA           21.00
    ## 100        Substitution        3807               NA           11.20
    ##     prop_prepped_served prop_diners_served relative_change_diners_served
    ## 1                    NA             0.0192                        2.9253
    ## 2                    NA             0.0087                        2.6045
    ## 3                    NA             0.0108                        1.6593
    ## 4                    NA             0.0100                        1.5873
    ## 5                    NA             0.0097                        1.4973
    ## 6                1.0000             0.6522                        1.3365
    ## 7                    NA             0.0052                        1.1344
    ## 8                    NA             0.0081                        1.0764
    ## 9                    NA             0.0151                        1.0442
    ## 10                   NA             0.0049                        1.0213
    ## 11                   NA             0.0091                        0.8573
    ## 12                   NA             0.0101                        0.8481
    ## 13                   NA             0.0175                        0.6739
    ## 14               0.7500             0.6337                        0.6396
    ## 15               1.0000             0.5281                        0.6396
    ## 16               0.8333             0.6098                        0.4951
    ## 17                   NA             0.0509                        0.4916
    ## 18               1.0000             0.4132                        0.4512
    ## 19                   NA             0.0059                        0.4491
    ## 20                   NA             0.0073                        0.3376
    ## 21               0.7500             0.4250                        0.3197
    ## 22               1.0000             0.3380                        0.3113
    ## 23               0.5556             0.3373                        0.3086
    ## 24                   NA             0.0201                        0.2850
    ## 25               1.0000             0.8669                        0.2744
    ## 26                   NA             0.0038                        0.2319
    ## 27                   NA             0.0067                        0.2237
    ## 28               1.0000             0.3913                        0.2150
    ## 29               0.8329             0.6337                        0.1385
    ## 30               0.7778             0.3857                        0.1027
    ## 31                   NA             0.0044                        0.0724
    ## 32                   NA             0.0052                        0.0596
    ## 33               1.0000             0.3620                        0.0350
    ## 34                   NA             0.0106                        0.0106
    ## 35                   NA             0.0080                        0.0081
    ## 36               0.8800             0.5366                       -0.0080
    ## 37               0.6256             0.4511                       -0.0124
    ## 38                   NA             0.0030                       -0.0185
    ## 39                   NA             0.0122                       -0.0239
    ## 40               0.8425             0.5249                       -0.0296
    ## 41                   NA             0.0030                       -0.0371
    ## 42                   NA             0.0075                       -0.0634
    ## 43               1.0000             0.4925                       -0.0712
    ## 44               0.8000             0.4878                       -0.0800
    ## 45                   NA             0.0067                       -0.0885
    ## 46                   NA             0.0066                       -0.1117
    ## 47               1.0000             0.2286                       -0.1133
    ## 48               0.5333             0.4827                       -0.1186
    ## 49               1.0000             0.2254                       -0.1258
    ## 50               1.0000             0.2420                       -0.1329
    ## 51                   NA             0.0108                       -0.1347
    ## 52               0.8000             0.4737                       -0.1349
    ## 53                   NA             0.0107                       -0.1460
    ## 54                   NA             0.0068                       -0.1537
    ## 55               0.6146             0.2181                       -0.1539
    ## 56                   NA             0.0132                       -0.1570
    ## 57               1.0000             0.4409                       -0.1753
    ## 58               0.8750             0.4361                       -0.1775
    ## 59                   NA             0.0064                       -0.1815
    ## 60               0.9061             0.2857                       -0.1831
    ## 61                   NA             0.0075                       -0.1853
    ## 62               0.7273             0.4378                       -0.1907
    ## 63                   NA             0.0074                       -0.1945
    ## 64               0.7500             0.3612                       -0.2093
    ## 65               0.6667             0.3487                       -0.2365
    ## 66                   NA             0.0076                       -0.2536
    ## 67                   NA             0.0076                       -0.2609
    ## 68               0.5000             0.2063                       -0.2610
    ## 69                   NA             0.0067                       -0.2755
    ## 70                   NA             0.0058                       -0.2840
    ## 71               0.7000             0.3857                       -0.2957
    ## 72               1.0000             0.3017                       -0.3114
    ## 73                   NA             0.0072                       -0.3139
    ## 74                   NA             0.0233                       -0.3176
    ## 75               1.0000             0.2736                       -0.3291
    ## 76               0.4288             0.1828                       -0.3579
    ## 77                   NA             0.0033                       -0.3815
    ## 78                   NA             0.0049                       -0.3864
    ## 79               0.4000             0.3300                       -0.4071
    ## 80                   NA             0.0066                       -0.4161
    ## 81               0.4297             0.3247                       -0.4167
    ## 82                   NA             0.0090                       -0.4260
    ## 83                   NA             0.0044                       -0.4271
    ## 84                   NA             0.0185                       -0.4564
    ## 85                   NA             0.0061                       -0.4585
    ## 86               1.0000             0.2369                       -0.4593
    ## 87               1.0000             0.2087                       -0.4600
    ## 88                   NA             0.0041                       -0.4673
    ## 89               0.5000             0.1448                       -0.4915
    ## 90               0.7500             0.3429                       -0.4960
    ## 91               1.0000             0.1889                       -0.5112
    ## 92               0.9167             0.1257                       -0.5123
    ## 93                   NA             0.0053                       -0.5264
    ## 94               0.5000             0.1869                       -0.5417
    ## 95               0.6004             0.2254                       -0.5784
    ## 96               0.5725             0.1577                       -0.6400
    ## 97               0.7158             0.1907                       -0.6432
    ## 98               0.5000             0.2394                       -0.6480
    ## 99                   NA             0.0028                       -0.6529
    ## 100                  NA             0.0029                       -0.7120
    ##     effect_direction
    ## 1                  1
    ## 2                  1
    ## 3                  1
    ## 4                  1
    ## 5                  1
    ## 6                  1
    ## 7                  1
    ## 8                  1
    ## 9                  1
    ## 10                 1
    ## 11                 1
    ## 12                 1
    ## 13                 1
    ## 14                 1
    ## 15                 1
    ## 16                 1
    ## 17                 1
    ## 18                 1
    ## 19                 1
    ## 20                 1
    ## 21                 1
    ## 22                 1
    ## 23                 1
    ## 24                 1
    ## 25                 1
    ## 26                 1
    ## 27                 1
    ## 28                 1
    ## 29                 1
    ## 30                 1
    ## 31                 1
    ## 32                 1
    ## 33                 1
    ## 34                 1
    ## 35                 1
    ## 36                 0
    ## 37                 0
    ## 38                 0
    ## 39                 0
    ## 40                 0
    ## 41                 0
    ## 42                 0
    ## 43                 0
    ## 44                 0
    ## 45                 0
    ## 46                 0
    ## 47                 0
    ## 48                 0
    ## 49                 0
    ## 50                 0
    ## 51                 0
    ## 52                 0
    ## 53                 0
    ## 54                 0
    ## 55                 0
    ## 56                 0
    ## 57                 0
    ## 58                 0
    ## 59                 0
    ## 60                 0
    ## 61                 0
    ## 62                 0
    ## 63                 0
    ## 64                 0
    ## 65                 0
    ## 66                 0
    ## 67                 0
    ## 68                 0
    ## 69                 0
    ## 70                 0
    ## 71                 0
    ## 72                 0
    ## 73                 0
    ## 74                 0
    ## 75                 0
    ## 76                 0
    ## 77                 0
    ## 78                 0
    ## 79                 0
    ## 80                 0
    ## 81                 0
    ## 82                 0
    ## 83                 0
    ## 84                 0
    ## 85                 0
    ## 86                 0
    ## 87                 0
    ## 88                 0
    ## 89                 0
    ## 90                 0
    ## 91                 0
    ## 92                 0
    ## 93                 0
    ## 94                 0
    ## 95                 0
    ## 96                 0
    ## 97                 0
    ## 98                 0
    ## 99                 0
    ## 100                0
