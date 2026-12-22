# Authenticated Received Chain (ARC) 
An ARC implementation based on [rfc8617](https://tools.ietf.org/html/rfc8617).

## Installation

Follow the [instructions](https://docs.halon.io/manual/comp_install.html#installation) in our manual to add our package repository and then run the command below.

### Ubuntu

```
apt-get install halon-extras-arc
```

### RHEL

```
yum install halon-extras-arc
```

## Example

This end-of-data example accepts a message that fails DMARC if a trusted ARC sealer reported `dmarc=pass`. It then seals the message for forwarding.

```
import { dmarc } from "extras://dmarc";
import { AuthenticationResults } from "extras://authentication-results";
import { ARC } from "extras://arc";

$trustedSealers = ["google.com", "microsoft.com"];

function arcOverride($chain, $dmarc, $trustedSealers)
{
	if ($chain["status"] != "pass") return false;

	// Start with the last sealer and work backwards, stopping at the first untrusted one
	for ($i = $chain["instance"]; $i >= 1; --$i)
	{
		$set = $chain["arcset"][$i];
		if (!in_array(str_lower($set["seal"]["tl"]["d"]), $trustedSealers)) return false;

		// Check if this sealer reported dmarc=pass for the same domain, ignoring quoted strings and comments
		$ar = pcre_replace(''/"(\\.|[^"\\])*"|\((\\.|[^()\\])*\)/'', " ", $set["aar"]["ar"]);
		$results = pcre_match_all(''/;\s*dmarc\s*=([^;]*)/i'', $ar);
		if (!$results or length($results[1]) != 1 or pcre_match(''/["()\\]/'', $ar)) continue;
		$from = pcre_match(''/^\s*pass\s(?:.*\s)?header\.from\s*=\s*(\S+)/i'', $results[1][0]);
		if ($from and in_array(str_lower($from[1]), [$dmarc["from"], $dmarc["pdomain"]])) return true;
	}
	return false;
}

$mail = $arguments["mail"];
$ip = $connection["remoteip"];
$helo = $connection["helo"]["host"];
$domain = $transaction["senderaddress"]["domain"];

$spf = spf_query($ip, $helo, $domain);
$dmarc = dmarc($mail, $ip, $helo, $domain);
$chain = ARC::chainValidate($mail);

if ($dmarc["result"] == "temperror") Defer("DMARC temporary error");
if ($dmarc["result"] == "permerror") Reject("DMARC permanent error");
if (in_array($dmarc["result"], ["reject", "quarantine"]) and !arcOverride($chain, $dmarc, $trustedSealers))
	Reject("DMARC policy violation");

// Seal only when forwarding, after all other modifications
if ($chain["status"] == "pass" or $chain["status"] == "none")
{
	$ar = AuthenticationResults()
		->SPF($spf, $helo, $domain, ["smtp.remote-ip" => $ip])
		->DKIM($mail)
		->DMARC($dmarc)
		->addMethod("arc", $chain["status"], ["header.oldest-pass" => $chain["oldestpass"] ?? "0"])
		->toString();
	ARC::seal($mail, "201805", "example.com", "arc", $chain, $ar, ["id" => true]);
}
```

A chain status of `pass` only means that the chain is intact, not that its sealers can be trusted. Anyone can seal a message and claim `dmarc=pass`. The example therefore only uses results from trusted sealers, and ignores everything before the first untrusted sealer it finds when working backwards.
