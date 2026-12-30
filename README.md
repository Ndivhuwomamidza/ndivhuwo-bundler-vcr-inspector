Bundler VCR Cassette Inspector

[![Gem Version](https://badge.fury.io/rb/bundler-vcr-inspector.svg)](https://rubygems.org/gems/bundler-vcr-inspector)
[![Total Downloads](https://img.shields.io/gem/dt/bundler-vcr-inspector.svg?color=emerald)](https://rubygems.org/gems/bundler-vcr-inspector)
[![Ruby Version](https://img.shields.io/badge/ruby-%3E%3D%203.0.0-red.svg)](https://www.ruby-lang.org)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://rubygems.org/gems/bundler-vcr-inspector)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Web App](https://img.shields.io/badge/Web_App-Live_Studio-purple.svg)](https://ais-pre-wft2yakpbvacw3bx36pzsc-754238660684.europe-west2.run.app)
[![Google Play](https://img.shields.io/badge/Google_Play-Store_App-green.svg)](https://play.google.com/store/apps/details?id=com.bundler.vcr.inspector)

> An offline network analyzer and dependency resolver simulator for Ruby Bundler real-world VCR test suites. Audits pairing integrity, detects redundant lookups, and generates minimal air-gapped mirror manifests with **zero third-party dependencies**.

---

## 🚀 Key Highlights

- **⚡ Zero Third-Party Dependencies**: 100% pure Ruby standard library. Installs in sub-seconds and introduces zero supply-chain risk or lockfile conflicts.
- **🔍 100% Pairing Integrity Audit**: Scans Artifice VCR cassettes (`spec/support/artifice/vcr_cassettes/`) and verifies every HTTP `request` has an exact matching `response`.
- **📊 Redundant Query Pinpointer**: Pinpoints high-frequency Compact Index queries (`/versions`, `/info/*`, `.gem` payloads) across isolated RSpec test examples.
- **🛡️ Air-Gapped Mirror Generator**: Generates minimal download and rsync manifests to seed enterprise internal mirrors (AWS S3, Nexus, Artifactory, internal VPCs).
- **🤖 Pro AI Flakiness Diagnostics**: Built-in support for Bundler VCR Pro AI test flakiness root-cause analysis and automated Artifice Rack mock stubs.

---

## 📦 Installation

Add this line to your application's `Gemfile`:

```ruby
gem "bundler-vcr-inspector"
And install via Bundler:
Bash
$ bundle install
Or install standalone via gem:
Bash
$ gem install bundler-vcr-inspector
💻 CLI Usage
Pass your recorded used_cassettes.txt file (or run without arguments to inspect the bundled Bundler macOS 26 / Ruby 4.0 test matrix):
Bash
$ bundler-vcr-inspector path/to/used_cassettes.txt
Sample Terminal Output
Text
==> Analyzing Bundler VCR Cassettes: used_cassettes.txt
Total Files:       1132
HTTP Pairs:        566
Unique Gems:       48
Categories:        {"info"=>490, "gems"=>76}
Hosts:             index.rubygems.org
Pairing Integrity: 100% OK

Top Queried Gems:
  1. rack               : 42 calls (+3 .gem download)
  2. rspec-core         : 38 calls (+2 .gem download)
  3. bundler            : 31 calls (+1 .gem download)
  4. diff-lcs           : 24 calls
  5. minitest           : 19 calls
  ...

----------------------------------------------------------------------
 [PRO UPGRADE] BUNDLER VCR PRO ($4.99/mo or $39.99/yr)
  * AI root-cause test failure and cassette flakiness diagnostics
  * Automated Artifice and Rack mock stub generator
  * Enterprise air-gapped package mirror sync scripts
  -> Subscribe: https://ais-pre-wft2yakpbvacw3bx36pzsc-754238660684.europe-west2.run.app
  -> Unlock in terminal: export BUNDLER_VCR_KEY=YOUR_KEY
----------------------------------------------------------------------
💎 Bundler VCR Pro & Enterprise
For teams maintaining mission-critical CI/CD pipelines, Bundler VCR Pro unlocks advanced automation:
Feature	Community (Free)	Pro ($4.99/mo)	Team CI ($29/mo)
HTTP Pairing Audit	✅	✅	✅
Top Queried Gems Matrix	✅	✅	✅
Zero-Dep Featherweight CLI	✅	✅	✅
AI Cassette Flakiness Root-Cause	❌	✅	✅
Automated Artifice & Rack Mock Stubs	❌	✅	✅
Air-Gapped Package Mirror Syncs	❌	✅	✅
Organization CI/CD Token Access	❌	❌	✅
Activating Pro in Your Terminal or CI
Once subscribed via the Web Studio or Google Play App, activate your license in your shell or CI environment:
Bash
# Add to ~/.bashrc, ~/.zshrc, or GitHub Actions Secrets:
export BUNDLER_VCR_KEY="PRO-AI-DIAG-YOUR-KEY"

# Run with Pro active:
bundler-vcr-inspector used_cassettes.txt
🛠️ Ruby API Usage
You can also use bundler-vcr-inspector directly inside your Ruby test scripts or RSpec before(:suite) hooks:
Ruby
require "bundler/vcr/inspector"

# Analyze a cassette list
analysis = Bundler::Vcr::Inspector.audit_file("spec/support/used_cassettes.txt")

# Access audit summary
summary = analysis.summary
puts "Total HTTP Pairs: #{summary[:total_pairs]}"
puts "Pairing Valid:    #{summary[:pairing_valid]}"

# Top queried gems
analysis.top_gems(5).each do |gem_name, stats|
  puts "#{gem_name}: #{stats[:total]} requests"
end
🧪 Development & Testing
Clone the repository and install dependencies:
Bash
$ git clone https://github.com/Ndivhuwomamidza/ndivhuwo-bundler-vcr-inspector.git
$ cd ndivhuwo-bundler-vcr-inspector
$ bundle install
Run the CLI locally against sample fixtures:
Bash
$ ruby -Ilib bin/bundler-vcr-inspector spec/fixtures/sample_cassettes.txt
🤝 Contributing
Bug reports and pull requests are welcome on GitHub at Ndivhuwomamidza/ndivhuwo-bundler-vcr-inspector. This project is intended to be a safe, welcoming space for collaboration.
Fork the Project
Create your Feature Branch (git checkout -b feature/AmazingFeature)
Commit your Changes (git commit -m 'Add some AmazingFeature')
Push to the Branch (git push origin feature/AmazingFeature)
Open a Pull Request
💖 Support & Sponsorship
If bundler-vcr-inspector saved you hours debugging CI flakiness or reduced your cassette payload sizes:
⭐ Star this repository on GitHub
☕ Sponsor the developer via GitHub Sponsors
🚀 Upgrade to Pro on Web Studio or Google Play
📜 License
The gem is available as open source under the terms of the MIT License.
Code
---

### How to Apply It on GitHub

1. Open your repository in your browser:  
   👉 **[https://github.com/Ndivhuwomamidza/ndivhuwo-bundler-vcr-inspector](https://github.com/Ndivhuwomamidza/ndivhuwo-bundler-vcr-inspector)**
2. Click on `README.md` → click the pencil icon (**Edit this file**).
3. Paste the markdown content above and click **Commit changes**.
