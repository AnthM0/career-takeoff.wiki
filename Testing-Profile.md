This is where I should write out the testing steps that I should take before a commit. We are progressing further and further and so we should try to test things more completely.

# Homepage Tests
- [ ] Click on the "Resume Engine" button
-> Goes to "Resume Engine" page

# Resume Engine Tests

## Create an Entry Tests

### Entry Edge Case Tests
- [ ] Click on the "+" button in a lane, enter no details, click Save
-> Prompt is generated to input a name

- [ ] Click on the "+" button in a lane, enter the same name as another entry, click Save
-> Entry is created with that name (SHOULD THROW AN ERROR)

- [ ] Click on the "+" button in a lane, enter a unique name, enter a start date after an end date, click Save
-> Prompt is generated to fix the dates

### Normal Entry Tests
- [ ] Click on the "+" button in a lane, enter a unique name, click Save
-> Entry is created with that name

- [ ] Click on the "+" button in a lane, enter a unique name, enter a start date and end date, click Save
-> Entry is created with that name, start and end date

- [ ] Click on the "+" button in a lane, enter a unique name, enter a start date and present, click Save
-> Entry is created with that name, start and present

- [ ] Click on the "+" button in a lane, enter a unique name, enter just an start date, click Save
-> Entry is created with that name and start date

- [ ] Click on the "+" button in a lane, enter a unique name, enter just an end date, click Save
-> Entry is created, but only end date is shown

### Custom Entry Fields
- [ ] Click on the "+" button in a lane, enter a unique name, enter create a new field, enter information for that field, click Save
-> Entry is created with that name and start date

