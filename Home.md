Welcome to the lunch_finder wiki!

Finally, we can remove all migrations excluding the current one:

cd db/migrate/ && ls | grep -v '20140427083434_create_structure' | xargs rm