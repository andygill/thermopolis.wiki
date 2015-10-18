Nested Structures

 * User
    - username :: Text
    - classes  :: [Text]

 * Config --  Compile time fixed things
   - webRoot   :: Text
   - superUser :: Text
   - classes   :: [Text]

 * PageInfo
   - pageUser   :: User
   - pageConfig :: Config
   - pagePath   :: Text
   
New model for things

 * Model
 * View
 * Controller

