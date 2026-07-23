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
    ##      Swap_type Global_yes_no Ingredient_foodgroup inclusion condition_cat
    ## 1   Plant Swap            No            Vegetable        No        Single
    ## 2   Plant Swap            No            Vegetable       Yes        Single
    ## 3   Plant Swap            No            Vegetable       Yes        Single
    ## 4   Plant Swap            No            Vegetable        No        Single
    ## 5   Plant Swap            No            Vegetable       Yes        Single
    ## 6   Plant Swap            No            Vegetable       Yes     Aggregate
    ## 7   Plant Swap            No                Grain        No        Single
    ## 8   Plant Swap            No                Grain       Yes        Single
    ## 9   Plant Swap            No                Grain       Yes        Single
    ## 10  Plant Swap            No                Grain        No        Single
    ## 11  Plant Swap            No                Grain       Yes        Single
    ## 12  Plant Swap            No                Grain       Yes     Aggregate
    ## 13  Plant Swap            No                Grain        No        Single
    ## 14  Plant Swap            No                Grain       Yes        Single
    ## 15  Plant Swap            No                Grain       Yes        Single
    ## 16  Plant Swap            No                Grain        No        Single
    ## 17  Plant Swap            No                Grain       Yes        Single
    ## 18  Plant Swap            No                Grain       Yes     Aggregate
    ## 19  Plant Swap            No             Mushroom        No        Single
    ## 20  Plant Swap            No             Mushroom       Yes        Single
    ## 21  Plant Swap            No             Mushroom       Yes        Single
    ## 22  Plant Swap            No             Mushroom        No        Single
    ## 23  Plant Swap            No             Mushroom       Yes        Single
    ## 24  Plant Swap            No             Mushroom       Yes     Aggregate
    ## 25    Addition           Yes            Vegetable        No        Single
    ## 26    Addition           Yes            Vegetable       Yes        Single
    ## 27    Addition           Yes            Vegetable       Yes        Single
    ## 28    Addition           Yes            Vegetable        No        Single
    ## 29    Addition           Yes            Vegetable       Yes        Single
    ## 30    Addition           Yes            Vegetable       Yes     Aggregate
    ## 31  Plant Swap            No                Grain        No        Single
    ## 32  Plant Swap            No                Grain       Yes        Single
    ## 33  Plant Swap            No                Grain       Yes        Single
    ## 34  Plant Swap            No                Grain        No        Single
    ## 35  Plant Swap            No                Grain       Yes        Single
    ## 36  Plant Swap            No                Grain       Yes     Aggregate
    ## 37    Addition            No            Vegetable        No        Single
    ## 38    Addition            No            Vegetable       Yes        Single
    ## 39    Addition            No            Vegetable       Yes        Single
    ## 40    Addition            No            Vegetable        No        Single
    ## 41    Addition            No            Vegetable       Yes        Single
    ## 42    Addition            No            Vegetable       Yes     Aggregate
    ## 43    Addition            No            Vegetable        No        Single
    ## 44    Addition            No            Vegetable       Yes        Single
    ## 45    Addition            No            Vegetable       Yes        Single
    ## 46    Addition            No            Vegetable        No        Single
    ## 47    Addition            No            Vegetable       Yes        Single
    ## 48    Addition            No            Vegetable       Yes     Aggregate
    ## 49     Blended           Yes             Mushroom        No        Single
    ## 50     Blended           Yes             Mushroom       Yes        Single
    ## 51     Blended           Yes             Mushroom       Yes        Single
    ## 52     Blended           Yes             Mushroom        No        Single
    ## 53     Blended           Yes             Mushroom       Yes        Single
    ## 54     Blended           Yes             Mushroom       Yes     Aggregate
    ## 55  Plant Swap           Yes                Grain        No        Single
    ## 56  Plant Swap           Yes                Grain       Yes        Single
    ## 57  Plant Swap           Yes                Grain       Yes        Single
    ## 58  Plant Swap           Yes                Grain        No        Single
    ## 59  Plant Swap           Yes                Grain       Yes        Single
    ## 60  Plant Swap           Yes                Grain       Yes     Aggregate
    ## 61     Blended           Yes               Legume        No        Single
    ## 62     Blended           Yes               Legume       Yes        Single
    ## 63     Blended           Yes               Legume       Yes        Single
    ## 64     Blended           Yes               Legume        No        Single
    ## 65     Blended           Yes               Legume       Yes        Single
    ## 66     Blended           Yes               Legume       Yes     Aggregate
    ## 67  Plant Swap           Yes                Grain        No        Single
    ## 68  Plant Swap           Yes                Grain       Yes        Single
    ## 69  Plant Swap           Yes                Grain       Yes        Single
    ## 70  Plant Swap           Yes                Grain        No        Single
    ## 71  Plant Swap           Yes                Grain       Yes        Single
    ## 72  Plant Swap           Yes                Grain       Yes     Aggregate
    ## 73     Blended            No                Grain        No        Single
    ## 74     Blended            No                Grain       Yes        Single
    ## 75     Blended            No                Grain       Yes        Single
    ## 76     Blended            No                Grain        No        Single
    ## 77     Blended            No                Grain       Yes        Single
    ## 78     Blended            No                Grain       Yes     Aggregate
    ## 79    Addition           Yes               Legume        No        Single
    ## 80    Addition           Yes               Legume       Yes        Single
    ## 81    Addition           Yes               Legume       Yes        Single
    ## 82    Addition           Yes               Legume        No        Single
    ## 83    Addition           Yes               Legume       Yes        Single
    ## 84    Addition           Yes               Legume       Yes     Aggregate
    ## 85     Blended           Yes             Mushroom        No        Single
    ## 86     Blended           Yes             Mushroom       Yes        Single
    ## 87     Blended           Yes             Mushroom       Yes        Single
    ## 88     Blended           Yes             Mushroom        No        Single
    ## 89     Blended           Yes             Mushroom       Yes        Single
    ## 90     Blended           Yes             Mushroom       Yes     Aggregate
    ## 91    Addition           Yes                Grain        No        Single
    ## 92    Addition           Yes                Grain       Yes        Single
    ## 93    Addition           Yes                Grain       Yes        Single
    ## 94    Addition           Yes                Grain        No        Single
    ## 95    Addition           Yes                Grain       Yes        Single
    ## 96    Addition           Yes                Grain       Yes     Aggregate
    ## 97     Blended            No             Mushroom        No        Single
    ## 98     Blended            No             Mushroom       Yes        Single
    ## 99     Blended            No             Mushroom        No        Single
    ## 100    Blended            No             Mushroom       Yes        Single
    ## 101    Blended            No             Mushroom        No        Single
    ## 102    Blended            No             Mushroom        No        Single
    ## 103    Blended            No             Mushroom        No        Single
    ## 104    Blended            No             Mushroom       Yes     Aggregate
    ## 105    Blended            No             Mushroom       Yes     Aggregate
    ## 106   Addition           Yes               Legume        No        Single
    ## 107   Addition           Yes               Legume       Yes        Single
    ## 108   Addition           Yes               Legume        No        Single
    ## 109   Addition           Yes               Legume       Yes        Single
    ## 110   Addition           Yes               Legume        No        Single
    ## 111   Addition           Yes               Legume        No        Single
    ## 112   Addition           Yes               Legume        No        Single
    ## 113   Addition           Yes               Legume       Yes     Aggregate
    ## 114   Addition           Yes               Legume       Yes     Aggregate
    ## 115    Blended            no               Legume        No        Single
    ## 116    Blended                             Legume       Yes        Single
    ## 117    Blended                             Legume        No        Single
    ## 118    Blended                             Legume       Yes        Single
    ## 119    Blended                             Legume        No        Single
    ## 120    Blended                             Legume        No        Single
    ## 121    Blended                             Legume        No        Single
    ## 122    Blended                             Legume       Yes     Aggregate
    ## 123    Blended                             Legume       Yes     Aggregate
    ## 124   Addition           Yes                Grain        No        Single
    ## 125   Addition           Yes                Grain       Yes        Single
    ## 126   Addition           Yes                Grain        No        Single
    ## 127   Addition           Yes                Grain       Yes        Single
    ## 128   Addition           Yes                Grain        No        Single
    ## 129   Addition           Yes                Grain        No        Single
    ## 130   Addition           Yes                Grain        No        Single
    ## 131   Addition           Yes                Grain       Yes     Aggregate
    ## 132   Addition           Yes                Grain       Yes     Aggregate
    ## 133    Blended           Yes               Legume        No        Single
    ## 134    Blended           Yes               Legume       Yes        Single
    ## 135    Blended           Yes               Legume        No        Single
    ## 136    Blended           Yes               Legume       Yes        Single
    ## 137    Blended           Yes               Legume        No        Single
    ## 138    Blended           Yes               Legume        No        Single
    ## 139    Blended           Yes               Legume        No        Single
    ## 140    Blended           Yes               Legume       Yes     Aggregate
    ## 141    Blended           Yes               Legume       Yes     Aggregate
    ## 142   Addition           Yes                Grain        No        Single
    ## 143   Addition           Yes                Grain       Yes        Single
    ## 144   Addition           Yes                Grain        No        Single
    ## 145   Addition           Yes                Grain       Yes        Single
    ## 146   Addition           Yes                Grain        No        Single
    ## 147   Addition           Yes                Grain        No        Single
    ## 148   Addition           Yes                Grain        No        Single
    ## 149   Addition           Yes                Grain       Yes     Aggregate
    ## 150   Addition           Yes                Grain       Yes     Aggregate
    ## 151    Blended            No             Mushroom        No        Single
    ## 152    Blended            No             Mushroom       Yes        Single
    ## 153    Blended            No             Mushroom        No        Single
    ## 154    Blended            No             Mushroom       Yes        Single
    ## 155    Blended            No             Mushroom        No        Single
    ## 156    Blended            No             Mushroom        No        Single
    ## 157    Blended            No             Mushroom        No        Single
    ## 158    Blended            No             Mushroom       Yes     Aggregate
    ## 159    Blended            No             Mushroom       Yes     Aggregate
    ## 160   Addition           Yes               Legume        No        Single
    ## 161   Addition           Yes               Legume       Yes        Single
    ## 162   Addition           Yes               Legume        No        Single
    ## 163   Addition           Yes               Legume       Yes        Single
    ## 164   Addition           Yes               Legume        No        Single
    ## 165   Addition           Yes               Legume        No        Single
    ## 166   Addition           Yes               Legume        No        Single
    ## 167   Addition           Yes               Legume       Yes     Aggregate
    ## 168   Addition           Yes               Legume       Yes     Aggregate
    ## 169   Addition           Yes                Grain        No        Single
    ## 170   Addition           Yes                Grain       Yes        Single
    ## 171   Addition           Yes                Grain        No        Single
    ## 172   Addition           Yes                Grain       Yes        Single
    ## 173   Addition           Yes                Grain        No        Single
    ## 174   Addition           Yes                Grain        No        Single
    ## 175   Addition           Yes                Grain        No        Single
    ## 176   Addition           Yes                Grain       Yes     Aggregate
    ## 177   Addition           Yes                Grain       Yes     Aggregate
    ## 178   Addition            No            Vegetable        No        Single
    ## 179   Addition            No            Vegetable       Yes        Single
    ## 180   Addition            No            Vegetable        No        Single
    ## 181   Addition            No            Vegetable       Yes        Single
    ## 182   Addition            No            Vegetable        No        Single
    ## 183   Addition            No            Vegetable        No        Single
    ## 184   Addition            No            Vegetable        No        Single
    ## 185   Addition            No            Vegetable       Yes     Aggregate
    ## 186   Addition            No            Vegetable       Yes     Aggregate
    ## 187   Addition            No            Vegetable        No        Single
    ## 188   Addition            No            Vegetable       Yes        Single
    ## 189   Addition            No            Vegetable        No        Single
    ## 190   Addition            No            Vegetable       Yes        Single
    ## 191   Addition            No            Vegetable        No        Single
    ## 192   Addition            No            Vegetable        No        Single
    ## 193   Addition            No            Vegetable        No        Single
    ## 194   Addition            No            Vegetable       Yes     Aggregate
    ## 195   Addition            No            Vegetable       Yes     Aggregate
    ## 196   Addition            No                Grain        No        Single
    ## 197   Addition            No                Grain       Yes        Single
    ## 198   Addition            No                Grain        No        Single
    ## 199   Addition            No                Grain       Yes        Single
    ## 200   Addition            No                Grain        No        Single
    ## 201   Addition            No                Grain        No        Single
    ## 202   Addition            No                Grain        No        Single
    ## 203   Addition            No                Grain       Yes     Aggregate
    ## 204   Addition            No                Grain       Yes     Aggregate
    ## 205   Addition            No            Vegetable        No        Single
    ## 206   Addition            No            Vegetable       Yes        Single
    ## 207   Addition            No            Vegetable        No        Single
    ## 208   Addition            No            Vegetable       Yes        Single
    ## 209   Addition            No            Vegetable        No        Single
    ## 210   Addition            No            Vegetable        No        Single
    ## 211   Addition            No            Vegetable        No        Single
    ## 212   Addition            No            Vegetable       Yes     Aggregate
    ## 213   Addition            No            Vegetable       Yes     Aggregate
    ## 214   Addition            No            Vegetable        No        Single
    ## 215   Addition            No            Vegetable       Yes        Single
    ## 216   Addition            No            Vegetable        No        Single
    ## 217   Addition            No            Vegetable       Yes        Single
    ## 218   Addition            No            Vegetable        No        Single
    ## 219   Addition            No            Vegetable        No        Single
    ## 220   Addition            No            Vegetable        No        Single
    ## 221   Addition            No            Vegetable       Yes     Aggregate
    ## 222   Addition            No            Vegetable       Yes     Aggregate
    ## 223   Addition            No                Grain        No        Single
    ## 224   Addition            No                Grain       Yes        Single
    ## 225   Addition            No                Grain        No        Single
    ## 226   Addition            No                Grain       Yes        Single
    ## 227   Addition            No                Grain        No        Single
    ## 228   Addition            No                Grain        No        Single
    ## 229   Addition            No                Grain        No        Single
    ## 230   Addition            No                Grain       Yes     Aggregate
    ## 231   Addition            No                Grain       Yes     Aggregate
    ## 232   Addition            No            Vegetable        No        Single
    ## 233   Addition            No            Vegetable       Yes        Single
    ## 234   Addition            No            Vegetable        No        Single
    ## 235   Addition            No            Vegetable       Yes        Single
    ## 236   Addition            No            Vegetable        No        Single
    ## 237   Addition            No            Vegetable        No        Single
    ## 238   Addition            No            Vegetable        No        Single
    ## 239   Addition            No            Vegetable       Yes     Aggregate
    ## 240   Addition            No            Vegetable       Yes     Aggregate
    ## 241   Addition            No            Vegetable        No        Single
    ## 242   Addition            No            Vegetable       Yes        Single
    ## 243   Addition            No            Vegetable        No        Single
    ## 244   Addition            No            Vegetable       Yes        Single
    ## 245   Addition            No            Vegetable        No        Single
    ## 246   Addition            No            Vegetable        No        Single
    ## 247   Addition            No            Vegetable        No        Single
    ## 248   Addition            No            Vegetable       Yes     Aggregate
    ## 249   Addition            No            Vegetable       Yes     Aggregate
    ## 250   Addition            No               Legume        No        Single
    ## 251   Addition            No               Legume       Yes        Single
    ## 252   Addition            No               Legume        No        Single
    ## 253   Addition            No               Legume       Yes        Single
    ## 254   Addition            No               Legume        No        Single
    ## 255   Addition            No               Legume        No        Single
    ## 256   Addition            No               Legume        No        Single
    ## 257   Addition            No               Legume       Yes     Aggregate
    ## 258   Addition            No               Legume       Yes     Aggregate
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
    ## 1               100.00%             34.12%                        32.34%
    ## 2                91.67%             12.57%                       -51.23%
    ## 3               100.00%             22.54%                       -12.58%
    ## 4               100.00%             17.32%                       -32.83%
    ## 5                61.46%             21.81%                       -15.39%
    ## 6               100.00%             25.78%                         0.00%
    ## 7               100.00%             22.74%                       -11.77%
    ## 8               100.00%             22.86%                       -11.33%
    ## 9                55.56%             33.73%                        30.86%
    ## 10              100.00%             28.86%                        11.95%
    ## 11              100.00%             33.80%                        31.13%
    ## 12              100.00%             25.78%                         0.00%
    ## 13               68.00%             25.68%                       -26.58%
    ## 14               77.78%             38.57%                        10.27%
    ## 15              100.00%             36.20%                         3.50%
    ## 16              100.00%             42.68%                        22.02%
    ## 17               90.61%             28.57%                       -18.31%
    ## 18               86.46%             34.98%                         0.00%
    ## 19              100.00%             38.67%                        35.81%
    ## 20              100.00%             41.32%                        45.12%
    ## 21               50.00%             14.48%                       -49.15%
    ## 22              100.00%             20.03%                       -29.67%
    ## 23               42.88%             18.28%                       -35.79%
    ## 24              100.00%             28.47%                         0.00%
    ## 25              100.00%             60.24%                        47.71%
    ## 26              100.00%             27.36%                       -32.91%
    ## 27               83.33%             60.98%                        49.51%
    ## 28              100.00%             21.02%                       -48.46%
    ## 29               50.00%             18.69%                       -54.17%
    ## 30              100.00%             40.78%                         0.00%
    ## 31               88.54%             60.03%                        13.21%
    ## 32              100.00%             49.25%                        -7.12%
    ## 33               80.00%             48.78%                        -8.00%
    ## 34              100.00%             45.91%                       -13.42%
    ## 35               87.50%             43.61%                       -17.75%
    ## 36               93.13%             53.02%                         0.00%
    ## 37              100.00%             49.64%                        28.44%
    ## 38              100.00%             20.87%                       -46.00%
    ## 39               75.00%             63.37%                        63.96%
    ## 40               75.00%             26.79%                       -30.69%
    ## 41              100.00%             18.89%                       -51.12%
    ## 42               90.00%             38.65%                         0.00%
    ## 43              100.00%             49.64%                        54.13%
    ## 44              100.00%             39.13%                        21.50%
    ## 45              100.00%             52.81%                        63.96%
    ## 46               50.00%             13.39%                       -58.42%
    ## 47               75.00%             42.50%                        31.97%
    ## 48               83.33%             32.21%                         0.00%
    ## 49              100.00%             71.07%                         4.48%
    ## 50               75.00%             34.29%                       -49.60%
    ## 51               50.00%             23.94%                       -64.80%
    ## 52              100.00%             64.94%                        -4.55%
    ## 53              100.00%             86.69%                        27.44%
    ## 54              100.00%             68.03%                         0.00%
    ## 55               85.00%             48.33%                        -9.59%
    ## 56               71.58%             19.07%                       -64.32%
    ## 57               60.04%             22.54%                       -57.84%
    ## 58               95.31%             58.66%                         9.73%
    ## 59              100.00%             44.09%                       -17.53%
    ## 60               90.32%             53.46%                         0.00%
    ## 61               83.33%             60.42%                        10.35%
    ## 62               70.00%             38.57%                       -29.57%
    ## 63               53.33%             48.27%                       -11.86%
    ## 64               71.43%             50.06%                        -8.57%
    ## 65               80.00%             47.37%                       -13.49%
    ## 66               76.92%             54.76%                         0.00%
    ## 67               75.00%             36.25%                       -17.24%
    ## 68               57.25%             15.77%                       -64.00%
    ## 69              100.00%             30.17%                       -31.14%
    ## 70               83.33%             50.06%                        14.28%
    ## 71              100.00%             23.69%                       -45.93%
    ## 72               80.00%             43.81%                         0.00%
    ## 73               80.00%             56.50%                         4.45%
    ## 74               72.73%             43.78%                       -19.07%
    ## 75               88.00%             53.66%                        -0.80%
    ## 76              100.00%             51.65%                        -4.52%
    ## 77               84.25%             52.49%                        -2.96%
    ## 78               88.37%             54.09%                         0.00%
    ## 79               57.14%             36.04%                       -21.11%
    ## 80               62.56%             45.11%                        -1.24%
    ## 81               66.67%             34.87%                       -23.65%
    ## 82              100.00%             56.07%                        22.75%
    ## 83               75.00%             36.12%                       -20.93%
    ## 84               76.52%             45.68%                         0.00%
    ## 85               66.67%             52.95%                        -4.88%
    ## 86               83.29%             63.37%                        13.85%
    ## 87               40.00%             33.00%                       -40.71%
    ## 88               75.00%             58.59%                         5.27%
    ## 89               42.97%             32.47%                       -41.67%
    ## 90               70.64%             55.66%                         0.00%
    ## 91              100.00%             33.09%                        18.56%
    ## 92              100.00%             65.22%                       133.65%
    ## 93               50.00%             20.63%                       -26.10%
    ## 94               80.00%             22.32%                       -20.03%
    ## 95              100.00%             24.20%                       -13.29%
    ## 96               91.23%             27.91%                         0.00%
    ## 97                 <NA>               <NA>                          <NA>
    ## 98                 <NA>              1.08%                       -13.47%
    ## 99                 <NA>              1.73%                        38.62%
    ## 100                <NA>              1.07%                       -14.60%
    ## 101                <NA>              0.78%                       -38.04%
    ## 102                <NA>              0.94%                       -25.20%
    ## 103                <NA>              1.51%                        20.37%
    ## 104                <NA>              1.22%                        -2.39%
    ## 105                <NA>              1.25%                         0.00%
    ## 106                <NA>               <NA>                          <NA>
    ## 107                <NA>              1.01%                        84.81%
    ## 108                <NA>              0.49%                       -10.69%
    ## 109                <NA>              0.73%                        33.76%
    ## 110                <NA>              0.60%                        10.53%
    ## 111                <NA>              0.51%                        -6.46%
    ## 112                <NA>              0.83%                        51.15%
    ## 113                <NA>              0.67%                        22.37%
    ## 114                <NA>              0.55%                         0.00%
    ## 115                <NA>              0.73%                       -28.51%
    ## 116                <NA>              0.29%                       -71.20%
    ## 117                <NA>              0.74%                       -27.48%
    ## 118                <NA>              0.76%                       -26.09%
    ## 119                <NA>              1.28%                        25.13%
    ## 120                <NA>              1.05%                         2.39%
    ## 121                <NA>              0.51%                       -49.69%
    ## 122                <NA>              0.76%                       -25.36%
    ## 123                <NA>              1.02%                         0.00%
    ## 124                <NA>              1.45%                       498.97%
    ## 125                <NA>              0.49%                       102.13%
    ## 126                <NA>              0.16%                       -35.37%
    ## 127                <NA>              0.52%                       113.44%
    ## 128                <NA>              0.32%                        32.36%
    ## 129                <NA>              0.78%                       221.40%
    ## 130                <NA>              0.46%                        91.31%
    ## 131                <NA>              0.87%                       260.45%
    ## 132                <NA>              0.24%                         0.00%
    ## 133                <NA>              1.52%                       -55.45%
    ## 134                <NA>              2.33%                       -31.76%
    ## 135                <NA>              5.21%                        52.68%
    ## 136                <NA>              5.09%                        49.16%
    ## 137                <NA>              1.78%                       -47.89%
    ## 138                <NA>              2.14%                       -37.24%
    ## 139                <NA>               <NA>                          <NA>
    ## 140                <NA>              1.85%                       -45.64%
    ## 141                <NA>              3.41%                         0.00%
    ## 142                <NA>              0.31%                       -23.48%
    ## 143                <NA>              0.59%                        44.91%
    ## 144                <NA>              0.66%                        60.96%
    ## 145                <NA>              1.08%                       165.93%
    ## 146                <NA>              0.18%                       -55.42%
    ## 147                <NA>              0.54%                        33.57%
    ## 148                <NA>               <NA>                          <NA>
    ## 149                <NA>              0.44%                         7.24%
    ## 150                <NA>              0.41%                         0.00%
    ## 151                <NA>              0.62%                       -60.53%
    ## 152                <NA>              0.90%                       -42.60%
    ## 153                <NA>              2.36%                        51.25%
    ## 154                <NA>              2.01%                        28.50%
    ## 155                <NA>              0.81%                       -48.20%
    ## 156                <NA>               <NA>                          <NA>
    ## 157                <NA>              1.78%                        14.20%
    ## 158                <NA>              1.32%                       -15.70%
    ## 159                <NA>              1.56%                         0.00%
    ## 160                <NA>              0.26%                       -67.35%
    ## 161                <NA>              0.58%                       -28.40%
    ## 162                <NA>              0.49%                       -38.74%
    ## 163                <NA>              0.75%                        -6.34%
    ## 164                <NA>              1.10%                        36.43%
    ## 165                <NA>               <NA>                          <NA>
    ## 166                <NA>              0.96%                        19.29%
    ## 167                <NA>              0.68%                       -15.37%
    ## 168                <NA>              0.81%                         0.00%
    ## 169                <NA>               <NA>                          <NA>
    ## 170                <NA>               <NA>                          <NA>
    ## 171                <NA>              0.26%                       -50.34%
    ## 172                <NA>               <NA>                          <NA>
    ## 173                <NA>              0.78%                        47.05%
    ## 174                <NA>              0.22%                       -58.22%
    ## 175                <NA>              0.43%                       -17.99%
    ## 176                <NA>              0.33%                       -38.15%
    ## 177                <NA>              0.53%                         0.00%
    ## 178                <NA>               <NA>                          <NA>
    ## 179                <NA>              1.75%                        67.39%
    ## 180                <NA>              0.88%                       -15.68%
    ## 181                <NA>              1.06%                         1.06%
    ## 182                <NA>              1.21%                        15.45%
    ## 183                <NA>              0.93%                       -11.49%
    ## 184                <NA>              0.51%                       -51.24%
    ## 185                <NA>              0.72%                       -31.39%
    ## 186                <NA>              1.05%                         0.00%
    ## 187                <NA>               <NA>                          <NA>
    ## 188                <NA>              1.51%                       104.42%
    ## 189                <NA>              0.75%                         1.78%
    ## 190                <NA>              0.67%                        -8.85%
    ## 191                <NA>              0.72%                        -1.75%
    ## 192                <NA>              0.85%                        14.82%
    ## 193                <NA>              0.46%                       -37.10%
    ## 194                <NA>              0.66%                       -11.17%
    ## 195                <NA>              0.74%                         0.00%
    ## 196                <NA>               <NA>                          <NA>
    ## 197                <NA>              1.92%                       292.53%
    ## 198                <NA>              0.50%                         1.91%
    ## 199                <NA>              0.91%                        85.73%
    ## 200                <NA>              0.48%                        -1.88%
    ## 201                <NA>              0.55%                        11.28%
    ## 202                <NA>              0.49%                         0.65%
    ## 203                <NA>              0.52%                         5.96%
    ## 204                <NA>              0.49%                         0.00%
    ## 205                <NA>              0.86%                        -7.08%
    ## 206                <NA>              0.67%                       -27.55%
    ## 207                <NA>              0.90%                        -2.82%
    ## 208                <NA>              0.74%                       -19.45%
    ## 209                <NA>              0.95%                         2.58%
    ## 210                <NA>              0.81%                       -11.94%
    ## 211                <NA>              0.60%                       -34.90%
    ## 212                <NA>              0.75%                       -18.53%
    ## 213                <NA>              0.92%                         0.00%
    ## 214                <NA>              0.56%                       -28.49%
    ## 215                <NA>              0.64%                       -18.15%
    ## 216                <NA>              0.80%                         3.59%
    ## 217                <NA>              0.41%                       -46.73%
    ## 218                <NA>              0.75%                        -3.28%
    ## 219                <NA>              0.41%                       -47.25%
    ## 220                <NA>              0.38%                       -50.65%
    ## 221                <NA>              0.44%                       -42.71%
    ## 222                <NA>              0.78%                         0.00%
    ## 223                <NA>              0.60%                        54.20%
    ## 224                <NA>              1.00%                       158.73%
    ## 225                <NA>              0.36%                        -6.02%
    ## 226                <NA>              0.97%                       149.73%
    ## 227                <NA>              0.41%                         5.51%
    ## 228                <NA>              1.03%                       164.75%
    ## 229                <NA>              0.77%                        98.36%
    ## 230                <NA>              0.81%                       107.64%
    ## 231                <NA>              0.39%                         0.00%
    ## 232                <NA>              0.40%                        28.98%
    ## 233                <NA>              0.38%                        23.19%
    ## 234                <NA>              0.31%                         0.00%
    ## 235                <NA>              0.30%                        -3.71%
    ## 236                <NA>               <NA>                          <NA>
    ## 237                <NA>              0.22%                       -28.27%
    ## 238                <NA>               <NA>                          <NA>
    ## 239                <NA>              0.30%                        -1.85%
    ## 240                <NA>              0.31%                         0.00%
    ## 241                <NA>              0.13%                       -83.89%
    ## 242                <NA>              0.49%                       -38.64%
    ## 243                <NA>              0.79%                         0.00%
    ## 244                <NA>              0.80%                         0.81%
    ## 245                <NA>               <NA>                          <NA>
    ## 246                <NA>              0.40%                       -49.35%
    ## 247                <NA>               <NA>                          <NA>
    ## 248                <NA>              0.28%                       -65.29%
    ## 249                <NA>              0.79%                         0.00%
    ## 250                <NA>              0.71%                       -37.31%
    ## 251                <NA>              0.66%                       -41.61%
    ## 252                <NA>              1.13%                         0.00%
    ## 253                <NA>              0.61%                       -45.85%
    ## 254                <NA>               <NA>                          <NA>
    ## 255                <NA>              0.39%                       -65.79%
    ## 256                <NA>               <NA>                          <NA>
    ## 257                <NA>              0.53%                       -52.64%
    ## 258                <NA>              1.13%                         0.00%
    ##     effection_direction
    ## 1                     1
    ## 2                     0
    ## 3                     0
    ## 4                     0
    ## 5                     0
    ## 6                     0
    ## 7                     0
    ## 8                     0
    ## 9                     1
    ## 10                    1
    ## 11                    1
    ## 12                    0
    ## 13                    0
    ## 14                    1
    ## 15                    1
    ## 16                    1
    ## 17                    0
    ## 18                    0
    ## 19                    1
    ## 20                    1
    ## 21                    0
    ## 22                    0
    ## 23                    0
    ## 24                    0
    ## 25                    1
    ## 26                    0
    ## 27                    1
    ## 28                    0
    ## 29                    0
    ## 30                    0
    ## 31                    1
    ## 32                    0
    ## 33                    0
    ## 34                    0
    ## 35                    0
    ## 36                    0
    ## 37                    1
    ## 38                    0
    ## 39                    1
    ## 40                    0
    ## 41                    0
    ## 42                    0
    ## 43                    1
    ## 44                    1
    ## 45                    1
    ## 46                    0
    ## 47                    1
    ## 48                    0
    ## 49                    1
    ## 50                    0
    ## 51                    0
    ## 52                    0
    ## 53                    1
    ## 54                    0
    ## 55                    0
    ## 56                    0
    ## 57                    0
    ## 58                    1
    ## 59                    0
    ## 60                    0
    ## 61                    1
    ## 62                    0
    ## 63                    0
    ## 64                    0
    ## 65                    0
    ## 66                    0
    ## 67                    0
    ## 68                    0
    ## 69                    0
    ## 70                    1
    ## 71                    0
    ## 72                    0
    ## 73                    1
    ## 74                    0
    ## 75                    0
    ## 76                    0
    ## 77                    0
    ## 78                    0
    ## 79                    0
    ## 80                    0
    ## 81                    0
    ## 82                    1
    ## 83                    0
    ## 84                    0
    ## 85                    0
    ## 86                    1
    ## 87                    0
    ## 88                    1
    ## 89                    0
    ## 90                    0
    ## 91                    1
    ## 92                    1
    ## 93                    0
    ## 94                    0
    ## 95                    0
    ## 96                    0
    ## 97                   NA
    ## 98                    0
    ## 99                    1
    ## 100                   0
    ## 101                   0
    ## 102                   0
    ## 103                   1
    ## 104                   0
    ## 105                   0
    ## 106                  NA
    ## 107                   1
    ## 108                   0
    ## 109                   1
    ## 110                   1
    ## 111                   0
    ## 112                   1
    ## 113                   1
    ## 114                   0
    ## 115                   0
    ## 116                   0
    ## 117                   0
    ## 118                   0
    ## 119                   1
    ## 120                   1
    ## 121                   0
    ## 122                   0
    ## 123                   0
    ## 124                   1
    ## 125                   1
    ## 126                   0
    ## 127                   1
    ## 128                   1
    ## 129                   1
    ## 130                   1
    ## 131                   1
    ## 132                   0
    ## 133                   0
    ## 134                   0
    ## 135                   1
    ## 136                   1
    ## 137                   0
    ## 138                   0
    ## 139                  NA
    ## 140                   0
    ## 141                   0
    ## 142                   0
    ## 143                   1
    ## 144                   1
    ## 145                   1
    ## 146                   0
    ## 147                   1
    ## 148                  NA
    ## 149                   1
    ## 150                   0
    ## 151                   0
    ## 152                   0
    ## 153                   1
    ## 154                   1
    ## 155                   0
    ## 156                  NA
    ## 157                   1
    ## 158                   0
    ## 159                   0
    ## 160                   0
    ## 161                   0
    ## 162                   0
    ## 163                   0
    ## 164                   1
    ## 165                  NA
    ## 166                   1
    ## 167                   0
    ## 168                   0
    ## 169                  NA
    ## 170                  NA
    ## 171                   0
    ## 172                  NA
    ## 173                   1
    ## 174                   0
    ## 175                   0
    ## 176                   0
    ## 177                   0
    ## 178                  NA
    ## 179                   1
    ## 180                   0
    ## 181                   1
    ## 182                   1
    ## 183                   0
    ## 184                   0
    ## 185                   0
    ## 186                   0
    ## 187                  NA
    ## 188                   1
    ## 189                   1
    ## 190                   0
    ## 191                   0
    ## 192                   1
    ## 193                   0
    ## 194                   0
    ## 195                   0
    ## 196                  NA
    ## 197                   1
    ## 198                   1
    ## 199                   1
    ## 200                   0
    ## 201                   1
    ## 202                   1
    ## 203                   1
    ## 204                   0
    ## 205                   0
    ## 206                   0
    ## 207                   0
    ## 208                   0
    ## 209                   1
    ## 210                   0
    ## 211                   0
    ## 212                   0
    ## 213                   0
    ## 214                   0
    ## 215                   0
    ## 216                   1
    ## 217                   0
    ## 218                   0
    ## 219                   0
    ## 220                   0
    ## 221                   0
    ## 222                   0
    ## 223                   1
    ## 224                   1
    ## 225                   0
    ## 226                   1
    ## 227                   1
    ## 228                   1
    ## 229                   1
    ## 230                   1
    ## 231                   0
    ## 232                   1
    ## 233                   1
    ## 234                   0
    ## 235                   0
    ## 236                  NA
    ## 237                   0
    ## 238                  NA
    ## 239                   0
    ## 240                   0
    ## 241                   0
    ## 242                   0
    ## 243                   0
    ## 244                   1
    ## 245                  NA
    ## 246                   0
    ## 247                  NA
    ## 248                   0
    ## 249                   0
    ## 250                   0
    ## 251                   0
    ## 252                   0
    ## 253                   0
    ## 254                  NA
    ## 255                   0
    ## 256                  NA
    ## 257                   0
    ## 258                   0

``` r
dd_data %>% drop_na(effection_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  group_by(condition) %>%
  summarise(sum(effection_direction),n())
```

    ## # A tibble: 3 × 3
    ##   condition           `sum(effection_direction)` `n()`
    ##   <chr>                                    <int> <int>
    ## 1 Chef Recommendation                         14    33
    ## 2 Ingredient Card                              8    34
    ## 3 Substitution                                13    33

``` r
dd_data %>% drop_na(effection_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  group_by(Ingredient_foodgroup) %>%
  summarise(sum(effection_direction),n())
```

    ## # A tibble: 4 × 3
    ##   Ingredient_foodgroup `sum(effection_direction)` `n()`
    ##   <chr>                                     <int> <int>
    ## 1 Grain                                        17    34
    ## 2 Legume                                        4    21
    ## 3 Mushroom                                      4    15
    ## 4 Vegetable                                    10    30

``` r
dd_data %>% drop_na(effection_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  group_by(Global_yes_no) %>%
  summarise(sum(effection_direction),n())
```

    ## # A tibble: 3 × 3
    ##   Global_yes_no `sum(effection_direction)` `n()`
    ##   <chr>                              <int> <int>
    ## 1 ""                                     0     3
    ## 2 "No"                                  21    57
    ## 3 "Yes"                                 14    40

``` r
dd_data %>% drop_na(effection_direction) %>%
  filter(inclusion=="Yes") %>%
  filter(condition!="Control") %>%
  group_by(Swap_type) %>%
  summarise(sum(effection_direction),n())
```

    ## # A tibble: 3 × 3
    ##   Swap_type  `sum(effection_direction)` `n()`
    ##   <chr>                           <int> <int>
    ## 1 Addition                           26    55
    ## 2 Blended                             4    24
    ## 3 Plant Swap                          5    21
