## use search() efficiently

to only get the email column from addressbook contacts:

```php
$filter = Tinebase_Model_Filter_FilterGroup::getFilterForModel(
            'Addressbook_Model_Contact',[['field' => 'type', 'operator' => 'equals', 'value' => 'user']]
          );
foreach ($adbCtrl->search($filter, null, false, [Tinebase_Backend_Sql_Abstract::IDCOL, 'email']) as $id => $email) {
  // do something with the email/id
}
```