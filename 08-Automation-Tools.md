As an engineering leader, time is a scarce resource, and any repetitive task should be evaluated and automated as able. 

Below is a high level overview of common automation tools to consider when evaluating how to create a scalable process.  
Note, examples are using this free online REST API: https://jsonplaceholder.typicode.com.

# Curl

[curl](https://curl.se) is a command-line tool for getting or sending data including files using [URL](https://en.wikipedia.org/wiki/URL) syntax.

Most machines have curl installed by default. To check if this is an option, open a terminal window and try: `curl --help`.

- To pull down response directly into the terminal: `curl https://jsonplaceholder.typicode.com/posts/1`.
- To download response into a file: `curl -o test.txt https://jsonplaceholder.typicode.com/posts`, note that is for an existing file.
    - To see the contents of that file: `cat test.txt`.
- To send data when using a POST: `curl --data "title=Hello&body=Hello world" https://jsonplaceholder.typicode.com/posts`
- To update data when using a PUT: `curl -X PUT -d "title=Hello" https://jsonplaceholder.typicode.com/posts/3`
- To delete data using DELETE: `curl -X DELETE https://jsonplaceholder.typicode.com/posts/3`
- Routes requiring auth use the user flag `curl -u userName:password` syntax: `curl -u carrie:12345 https://xxx`
- To follow redirects, use the `-L` flag: `curl -L http://google.com` will redirect successfully to https://www.google.com.
- To upload file "hello.txt" to FTP: `curl -u name@example.com:12345! -T hello.txt ftp://ftp.carriemedia.com`
- To download that file from FTP: `curl -u name@example.com:12345! -O ftp://ftp.carriemedia.com/hello.txt`

NOTES: 

- The `-X` or `--requests` option is to specify the request method to use when communicating with an HTTP server.
- The `-d` or `--data` option is to send data in a POST request. [More examples here](https://www.warp.dev/terminus/curl-post-request)

## Use Cases

Could use to pull down stats from GitHub or Jira if tools are unavailable.  
Though, try first to purchase existing tools like [Jellyfish's Team Health](https://jellyfish.co/solutions/team-health) that already connects Jira & GitHub data in a meaningful UX.

### Jira

Create PAT (Personal Access Token) via https://id.atlassian.com/manage-profile/security/api-tokens page.

Use that token directly in a curl command as follows to get a specific issue:

```
curl --request GET \
  --url 'https://your-domain.atlassian.net/rest/api/3/issue/{issueIdOrKey}' \
  --user 'email@example.com:<api_token>' \
  --header 'Accept: application/json'
```

or another format (`jq -C` is for colorful JSON output):

```
curl -u email@example.com:<api_token> https:/your-domain.atlassian.net/rest/api/3/issue/FAM-493 | jq -C
```

Note: If you want to use that token in code, it will need to be Base64 encoded.

Check out a ton more [jira shell script ideas here](https://github.com/sparxsys/jira-shell-scripts)!

# CLIs

Command Line Interfaces (CLIs) are useful to interact with third party tools.

- [GitHub CLI](https://cli.github.com) with [commands listed out here](https://cli.github.com/manual).

Example: 

First, you must authenticate...  
There is a [gh auth login --with-token](https://cli.github.com/manual/gh_auth_login) in the docs that provides an example for reading from a file. 

Or for GitHub Action options, read through https://josh-ops.com/posts/gh-auth-login-in-actions for more options available.

```terminal
gh auth login --with-token < token.txt

curl -H "Authorization: Bearer $GH_TOKEN" \
 -s "https://api.github.com/search/issues?q=type:pr+author:$AUTHOR+user:KonaCoder+created:>=2022-07-01" | jq '.total_count'
```

- `-s` or `--silent` disables the progress meter.
- `-H` or `--header` is for extra header to include in information sent.
- `| jq` pretty prints the JSON output, which makes the JSON more readable.
    - This command saves you time because you no longer need to copy the output and format it in a text editor just to make it more readable.
    - Learn more about `jq` via their manual: https://jqlang.github.io/jq/manual or this helpful blog: https://codehannah.nyc/posts/jq.
    - By appending the jq command we can ask to only look at the contents of the "total_count" key: `| jq '.total_count'`.

# GitHub Actions

Add automation into the pipeline workflow like labeling PRs based on # of files changed and # of lines affected. 

For example, using https://github.com/marketplace/actions/pull-request-size-labelling and adding a yaml file at the root of a repo: `~/.github/workflows/pr_size_labeling.yml` with the following contents:

```
name: "Pull Request Size Labelling"
on:
  pull_request:
    types:
      - opened
      - reopened
      - synchronize
jobs:
  addLabels:
    runs-on: ubuntu-latest
    steps:
      - uses: JoshwJB/pull-request-size-labelling-probot@v1.2.1
        env:
          GITHUB_TOKEN: ${{ secrets.API_CALLS_TOKEN }}
```

Labels will be applied to PRs as a result that helps in coaching engineers on working iteratively via surfacing this data in a meaningful way.  
 
# Google Tools

Automate things using google drive plugs.

For example, from Google Docs or Sheets --> Extensions --> [App Scripts](https://script.google.com) is a fun place to create reusable tasks.

- Interesting use case of [Jira REST API in script for Google Sheets here](https://github.com/chrisurban/jira-sprint-reporting/blob/master/general-query.gs).

Or in Google Docs --> type `@` and there are a plethora of options at your fingertips to use [smart ships and building blocks](https://support.google.com/docs/answer/10710316).  For example:

- `@date` to insert a date chip
- `@name` to insert a person chip
- `@titleOfMeeting` + tab to create meeting notes for the selected meeting.

Even more advanced option would be to create a [Google App](https://developers.google.com/apps-script/guides/web) to securely pass in a token if shared with others.

- Give this

# Ansible

[Ansible](https://www.ansible.com) can help you demonstrate value and deliver efficiencies for your organization.

It is an open source, command-line IT automation software application written in Python. It can configure systems, deploy software, and orchestrate advanced workflows to support application deployment, system updates, and more.

# Terraform

Automate infrastructure on any cloud with [Terraform](https://www.terraform.io).

## Use Cases

Could create consistent Datadog [monitors](https://registry.terraform.io/providers/DataDog/datadog/latest/docs/resources/monitor) across teams. Great blog article showing how to do this by [Datadog here](https://www.datadoghq.com/blog/managing-datadog-with-terraform).