1. Update ruby version and rails version - reference Gemfile.rb and set local/global ruby version use
2. Edit s3 bucket policy to allow public read and edit public access setting allow public access 
3. Run `flyctl launch`
4. If needed run the `flyctl postgres attach [POSTGRES APP] [flags]`
5. Run `flyctl deploy`
6. Run `flyctl ssh console -C '/app/bin/rails db:seed'`
7. Run `flyctl open`