**Note that portions of this documentation may be outdated, but it should serve as a good starting point for clean-up and updating.**

<p>A local environment for new projects can be created using Vagrant and Puppet. This will create a virtual machine that closely mirrors the final production environment in order to minimize the risk of code functioning locally but not in production.</p>
<h2><strong>Software required</strong></h2>
<ul>
	<li>Vagrant - <a href="http://www.vagrantup.com" target="_blank">http://www.vagrantup.com</a></li>
	<li>Virtualbox -- <a href="http://www.virtualbox.org" target="_blank">http://www.virtualbox.org</a></li>
	<li>Virtualbox Extension Pack -- <a href="https://www.virtualbox.org/wiki/Downloads" target="_blank">https://www.virtualbox.org/wiki/Downloads</a></li>
</ul>
<h2><strong>Preparing your local environment</strong></h2>
<ol>
	<li>Install latest Virtualbox -- <a href="https://www.virtualbox.org/wiki/Downloads" target="_blank">https://www.virtualbox.org/wiki/Downloads</a>. <strong>If you are running Win 7 install 4.2.x</strong></li>
	<li>Install latest Virtualbox Extension Pack -- <a href="https://www.virtualbox.org/wiki/Downloads" target="_blank">https://www.virtualbox.org/wiki/Downloads</a>. <strong>Should match your Virtualbox version</strong></li>
	<li>Install Vagrant (currently tested with 1.3.5) -- <a href="http://downloads.vagrantup.com" target="_blank">http://downloads.vagrantup.com</a></li>
</ol>
<h2><strong>Getting Vagrant environment set up</strong></h2>
<p>Starting from within the root of your project (an existing project which already has a vagrant/puppet configured or starting a new project from the <a href="http://km.forumone.com/wiki/starting-new-project">Drupal Starter Project</a>), do the following:</p>
<ol>
	<li><span style="line-height: 1.5;">Create VM by running &quot;vagrant up&quot; (This step will take long (might be 5+ minutes) as all necessary components are being downloaded and installed)</span></li>
	<li>
		<ul>
			<li>If you get an error re-provision the VM by running &quot;vagrant provision&quot; to see if this resolves the issue</li>
		</ul>
	</li>
	<li>SSH into VM by running &quot;vagrant ssh&quot;</li>
	<li>Navigate to VM docroot by running &quot;cd /vagrant/public&quot;</li>
	<li>Copy sites/default/settings.vm.php to sites/default/settings.php</li>
	<li>Install Drupal using custom install profile by running &quot;drush si [profile] -y&quot; and following prompts</li>
</ol>
<p>That is it. Try accessing the site at localhost:8080 or alter your hosts file (on your host OS) to point to a hostname of your choice at 127.0.0.1</p>
<p>&nbsp;</p>
<h2><strong>Troubleshooting</strong></h2>
<p>Occasionally some issues may occur that prevent you from loading the virtual machine. Below are some common issues that others have experienced.</p>
<h3>General</h3>
<p>If the virtual machine does not boot up and you get a message saying there was a timeout, try launching the VM through the Virtualbox interface to get more detailed information.</p>
<h3>Macintosh machines</h3>
<ul>
	<li>If you experience errors when sharing the folder over NFS you may need to enable File Sharing in System Preferences -&gt; Sharing</li>
	<li>If you&#39;ve updated to Mavericks and Virtualbox is no longer working, try the following command:<br />
		sudo /Library/StartupItems/VirtualBox/VirtualBox restart</li>
	<li>If you are prompted to enter your password when SSHing from the VM ensure your SSH private key is in the keychain by running &quot;ssh-add -K ~/.ssh/id_rsa&quot; from your machine</li>
</ul>
<h3>Linux machines</h3>
<ul>
	<li>If you experience errors when sharing the folder over NFS you may need to install the appropriate NFS packages, on Ubuntu you will need to run &quot;sudo apt-get install nfs-kernel-server&quot;</li>
</ul>
<h3>Windows machines</h3>
<ul>
	<li>Virtualbox requires the Intel Virtualization Technology for Directed I/O (VT-d) be enabled, if you receive a message saying that the VM requires a 64 bit processor and you only have an i686 processor this may be the cause</li>
	<li>Virtualbox may trigger a Windows Firewall popup to allow ports to be shared</li>
	<li>If the provisioning fails with errors on ports.conf or sites.xml this may be due to CRLF issues with the configuration files, to resolve this take the following actions:
		<ol>
			<li>git config --global --edit</li>
			<li>Add line if missing: [core]</li>
			<li>Below that line add line: autocrlf = input</li>
		</ol>
	</li>
	<li>
		<div>if your ssh key information does not correctly forward, you can copy your ssh private key to ~/.ssh and chmod it 700</div>
	</li>
	<li>
		<div><span style="line-height: 1.5;">if git says everything is changed, it&#39;s probably the line endings issues you&#39;ve most likely seen before, doing &quot;git add -u&quot; should just remove them from the list (and not add them to be committed)</span></div>
	</li>
</ul>
<div>&nbsp;</div>
<h2><strong>VM software</strong></h2>
<ul>
	<li>CentOS 6.4</li>
	<li>Apache 2.2 or nginx 1.0.15</li>
	<li>PHP 5.3.3 with mod_php, PHP-FPM and following extensions:
		<ul>
			<li>XML</li>
			<li>PDO</li>
			<li>GD</li>
			<li>MBString</li>
			<li>MySQL</li>
			<li>memcached</li>
		</ul>
	</li>
	<li>Percona 5.5</li>
	<li>Apache Solr 3.6.2</li>
	<li>memcached 1.4.4</li>
	<li>Varnish 3.0.5</li>
	<li>Mailcatcher</li>
	<li>Ruby 1.9.3-p448 with the following gems:
		<ul>
			<li>Breakpoint 2.0.7</li>
			<li>Bundler 1.3.5</li>
			<li>Capistrano 3.0.1</li>
			<li>Chunky PNG 1.2.9</li>
			<li>Compass 0.12.2</li>
			<li>FSSM 0.2.10</li>
			<li>i18n 0.6.5</li>
			<li>Modular Scale 1.0.6</li>
			<li>Net SCP 1.1.2</li>
			<li>Net SSH 2.7.0</li>
			<li>Rake 10.1.0</li>
			<li>SASS 3.2.12</li>
			<li>SASSY Math 1.5</li>
			<li>Singularity Extras 0.0.3</li>
			<li>SingularityGS 1.1.2</li>
			<li>SSHKit 1.1.0</li>
			<li>Term ANSI Color 1.2.2</li>
			<li>TINS 0.12.0</li>
		</ul>
	</li>
	<li>Node.js 0.8.0 with the following packages:
		<ul>
			<li>Grunt ~0.4.1</li>
			<li>Grunt JSHint ~0.2.0</li>
			<li>Grunt NodeUnit ~0.1.2</li>
			<li>Grunt Uglify ~0.2.</li>
			<li>Grunt Concat ~0.3.0</li>
			<li>Grunt Watch ~0.4.0</li>
			<li>Grunt Compass ~0.2.0</li>
			<li>Grunt CSSMin ~0.6.1</li>
			<li>Grunt Coffee ~0.7.0</li>
			<li>Grunt Shell ~0.4.0</li>
		</ul>
	</li>
</ul>
<h2><strong>Performance</strong></h2>
<p>By default Virtualbox will only use a single CPU. Below is a snippet of code that can be added to a file in ~/.vagrant.d/Vagrantfile or C:\Users\[username]\.vagrant.d\Vagrantfile on Windows to use 4 CPUs whenever that settings isn&#39;t present in a per-project Vagrantfile.</p>
<pre>
Vagrant.configure(&quot;2&quot;) do |config|
  config.vm.provider :virtualbox do |vb|
    # Change default Virtualbox settings
    vb.customize [&quot;modifyvm&quot;, :id, &quot;--cpuexecutioncap&quot;, &quot;90&quot;, &quot;--memory&quot;, &quot;4096&quot;, &quot;--cpus&quot;, &quot;4&quot;]
  end
end</pre>
<h2><strong>Drush Alias File</strong></h2>
<p>An example alias file to connect with a Drupal site running in Virtualbox:</p>
<pre>
<span style="line-height: 1.5;">$aliases[&#39;local&#39;] = array(
  &#39;parent&#39; =&gt; &#39;@parent&#39;,
  &#39;uri&#39; =&gt; &#39;http://10.11.12.14&#39;,
  &#39;root&#39; =&gt; &#39;/vagrant/public&#39;,
  &#39;remote-host&#39; =&gt; &#39;10.11.12.14&#39;,
  &#39;remote-user&#39; =&gt; &#39;vagrant&#39;,
  &#39;ssh-options&#39; =&gt; &quot;-i ~/.vagrant.d/insecure_private_key -l vagrant&quot;,
  &#39;db-url&#39; =&gt; &#39;mysql://drupal:drupal@10.11.12.14:3306/drupal&#39;,
  &#39;databases&#39; =&gt; array (
    &#39;default&#39; =&gt; array (
      &#39;default&#39; =&gt; array (
        &#39;database&#39; =&gt; &#39;drupal&#39;,
        &#39;username&#39; =&gt; &#39;drupal&#39;,
        &#39;password&#39; =&gt; &#39;drupal&#39;,
        &#39;host&#39; =&gt; &#39;10.11.12.14&#39;,
        &#39;port&#39; =&gt; &#39;&#39;,
        &#39;driver&#39; =&gt; &#39;mysql&#39;,
        &#39;prefix&#39; =&gt; &#39;&#39;,
      ),
    ),
  ),
);
</span></pre>
<p>Using this to synchronize the database from the host OS requires the use of the <a href="https://drupal.org/project/drush_sql_sync_pipe" target="_blank">Drush SQL Sync Pipe module</a>.&nbsp;</p>
