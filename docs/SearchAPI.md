# \SearchAPI

All URIs are relative to */service/rest*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListSearch**](SearchAPI.md#ListSearch) | **Get** /v1/search | Search components
[**ListSearchAssets**](SearchAPI.md#ListSearchAssets) | **Get** /v1/search/assets | Search assets
[**ListSearchAssetsDownload**](SearchAPI.md#ListSearchAssetsDownload) | **Get** /v1/search/assets/download | Search and download asset
[**ListSearchRepositories**](SearchAPI.md#ListSearchRepositories) | **Get** /v1/search/repositories | List the repositories that contain a specific component version
[**ListSearchSuggest**](SearchAPI.md#ListSearchSuggest) | **Get** /v1/search/suggest | Get search suggestions for autocomplete
[**ListSearchVersions**](SearchAPI.md#ListSearchVersions) | **Get** /v1/search/versions | Browse the distinct versions of a component



## ListSearch

> PageComponentXO ListSearch(ctx).ContinuationToken(continuationToken).Sort(sort).Direction(direction).Timeout(timeout).Q(q).Repository(repository).RepositoryName(repositoryName).Format(format).Group(group).Name(name).Version(version).Prerelease(prerelease).LastUpdated(lastUpdated).LastBlobUpdated(lastBlobUpdated).Md5(md5).Sha1(sha1).Sha256(sha256).Sha512(sha512).AnsibleGalaxyNamespace(ansibleGalaxyNamespace).AnsibleGalaxyName(ansibleGalaxyName).AnsibleGalaxyVersion(ansibleGalaxyVersion).ComposerVendor(composerVendor).ComposerPackage(composerPackage).ComposerVersion(composerVersion).ComposerDescription(composerDescription).ComposerKeywords(composerKeywords).ConanBaseVersion(conanBaseVersion).ConanChannel(conanChannel).ConanRevision(conanRevision).ConanPackageId(conanPackageId).ConanPackageRevision(conanPackageRevision).DockerImageName(dockerImageName).DockerImageTag(dockerImageTag).DockerLayerId(dockerLayerId).DockerContentDigest(dockerContentDigest).DockerOs(dockerOs).DockerArchitecture(dockerArchitecture).DockerLabels(dockerLabels).DockerAuthor(dockerAuthor).MavenGroupId(mavenGroupId).MavenArtifactId(mavenArtifactId).MavenBaseVersion(mavenBaseVersion).MavenExtension(mavenExtension).MavenClassifier(mavenClassifier).Gavec(gavec).NpmScope(npmScope).NpmAuthor(npmAuthor).NpmDescription(npmDescription).NpmKeywords(npmKeywords).NpmLicense(npmLicense).NpmTaggedIs(npmTaggedIs).NpmTaggedNot(npmTaggedNot).NugetId(nugetId).NugetTags(nugetTags).NugetTitle(nugetTitle).NugetAuthors(nugetAuthors).NugetDescription(nugetDescription).NugetSummary(nugetSummary).NugetIsPrerelease(nugetIsPrerelease).OciImageName(ociImageName).OciImageTag(ociImageTag).OciContentDigest(ociContentDigest).OpenvsxPublisher(openvsxPublisher).OpenvsxTargetPlatform(openvsxTargetPlatform).P2PluginName(p2PluginName).PubAssetKind(pubAssetKind).PypiClassifiers(pypiClassifiers).PypiDescription(pypiDescription).PypiKeywords(pypiKeywords).PypiSummary(pypiSummary).RawName(rawName).RubygemsDescription(rubygemsDescription).RubygemsPlatform(rubygemsPlatform).RubygemsSummary(rubygemsSummary).SwiftScope(swiftScope).SwiftAssetKind(swiftAssetKind).Tag(tag).TerraformProvider(terraformProvider).TerraformNamespace(terraformNamespace).TerraformName(terraformName).YumArchitecture(yumArchitecture).YumName(yumName).Execute()

Search components



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	continuationToken := "continuationToken_example" // string | A token returned by a prior request. If present, the next page of results are returned (optional)
	sort := "sort_example" // string | The field to sort the results against, if left empty, a sort based on match weight will be used. (optional)
	direction := "direction_example" // string | The direction to sort records in, defaults to ascending ('asc') for all sort fields, except version, which defaults to descending ('desc') (optional)
	timeout := int32(56) // int32 | How long to wait for search results in seconds. If this value is not provided, the system default timeout will be used. (optional)
	q := "q_example" // string | Query by keyword (optional)
	repository := "repository_example" // string | Repository name (optional)
	repositoryName := "repositoryName_example" // string | Repository name (optional)
	format := "format_example" // string | Query by format (optional)
	group := "group_example" // string | Component group (optional)
	name := "name_example" // string | Component name (optional)
	version := "version_example" // string | Component version (optional)
	prerelease := "prerelease_example" // string | Prerelease version flag (optional)
	lastUpdated := "lastUpdated_example" // string | Asset last modified time (optional)
	lastBlobUpdated := "lastBlobUpdated_example" // string | Asset last modified time (UI) (optional)
	md5 := "md5_example" // string | Specific MD5 hash of component's asset (optional)
	sha1 := "sha1_example" // string | Specific SHA-1 hash of component's asset (optional)
	sha256 := "sha256_example" // string | Specific SHA-256 hash of component's asset (optional)
	sha512 := "sha512_example" // string | Specific SHA-512 hash of component's asset (optional)
	ansibleGalaxyNamespace := "ansibleGalaxyNamespace_example" // string | ansible-galaxy namespace (optional)
	ansibleGalaxyName := "ansibleGalaxyName_example" // string | ansible-galaxy name (optional)
	ansibleGalaxyVersion := "ansibleGalaxyVersion_example" // string | ansible-galaxy version (optional)
	composerVendor := "composerVendor_example" // string | Vendor (optional)
	composerPackage := "composerPackage_example" // string | Package (optional)
	composerVersion := "composerVersion_example" // string | Version (optional)
	composerDescription := "composerDescription_example" // string | Composer Description (optional)
	composerKeywords := "composerKeywords_example" // string | Composer Keywords (optional)
	conanBaseVersion := "conanBaseVersion_example" // string | Conan base version (optional)
	conanChannel := "conanChannel_example" // string | Conan channel (optional)
	conanRevision := "conanRevision_example" // string | Conan recipe revision (optional)
	conanPackageId := "conanPackageId_example" // string | Conan package id (optional)
	conanPackageRevision := "conanPackageRevision_example" // string | Conan package revision (optional)
	dockerImageName := "dockerImageName_example" // string | Docker image name (optional)
	dockerImageTag := "dockerImageTag_example" // string | Docker image tag (optional)
	dockerLayerId := "dockerLayerId_example" // string | Docker layer ID (optional)
	dockerContentDigest := "dockerContentDigest_example" // string | Docker content digest (optional)
	dockerOs := "dockerOs_example" // string | Docker image OS (optional)
	dockerArchitecture := "dockerArchitecture_example" // string | Docker image architecture (optional)
	dockerLabels := "dockerLabels_example" // string | Docker image labels (optional)
	dockerAuthor := "dockerAuthor_example" // string | Docker image author (optional)
	mavenGroupId := "mavenGroupId_example" // string | Maven groupId (optional)
	mavenArtifactId := "mavenArtifactId_example" // string | Maven artifactId (optional)
	mavenBaseVersion := "mavenBaseVersion_example" // string | Maven base version (optional)
	mavenExtension := "mavenExtension_example" // string | Maven extension of component's asset (optional)
	mavenClassifier := "mavenClassifier_example" // string | Maven classifier of component's asset (optional)
	gavec := "gavec_example" // string | Group asset version extension classifier (optional)
	npmScope := "npmScope_example" // string | npm scope (optional)
	npmAuthor := "npmAuthor_example" // string | npm author (optional)
	npmDescription := "npmDescription_example" // string | npm description (optional)
	npmKeywords := "npmKeywords_example" // string | npm keywords (optional)
	npmLicense := "npmLicense_example" // string | npm license (optional)
	npmTaggedIs := "npmTaggedIs_example" // string | npm tagged is (optional)
	npmTaggedNot := "npmTaggedNot_example" // string | npm tagged not (optional)
	nugetId := "nugetId_example" // string | NuGet id (optional)
	nugetTags := "nugetTags_example" // string | NuGet tags (optional)
	nugetTitle := "nugetTitle_example" // string | NuGet title (optional)
	nugetAuthors := "nugetAuthors_example" // string | NuGet authors (optional)
	nugetDescription := "nugetDescription_example" // string | NuGet description (optional)
	nugetSummary := "nugetSummary_example" // string | NuGet summary (optional)
	nugetIsPrerelease := "nugetIsPrerelease_example" // string | NuGet prerelease (optional)
	ociImageName := "ociImageName_example" // string | OCI image name (optional)
	ociImageTag := "ociImageTag_example" // string | OCI image tag (optional)
	ociContentDigest := "ociContentDigest_example" // string | OCI content digest (optional)
	openvsxPublisher := "openvsxPublisher_example" // string | Open VSX extension publisher (optional)
	openvsxTargetPlatform := "openvsxTargetPlatform_example" // string | Open VSX extension target platform (optional)
	p2PluginName := "p2PluginName_example" // string | p2 plugin name (optional)
	pubAssetKind := "pubAssetKind_example" // string | Pub asset kind (PACKAGE, PACKAGE_METADATA, VERSION_METADATA, ADVISORIES) (optional)
	pypiClassifiers := "pypiClassifiers_example" // string | PyPI classifiers (optional)
	pypiDescription := "pypiDescription_example" // string | PyPI description (optional)
	pypiKeywords := "pypiKeywords_example" // string | PyPI keywords (optional)
	pypiSummary := "pypiSummary_example" // string | PyPI summary (optional)
	rawName := "rawName_example" // string | Raw asset filename (basename) (optional)
	rubygemsDescription := "rubygemsDescription_example" // string | RubyGems description (optional)
	rubygemsPlatform := "rubygemsPlatform_example" // string | RubyGems platform (optional)
	rubygemsSummary := "rubygemsSummary_example" // string | RubyGems summary (optional)
	swiftScope := "swiftScope_example" // string | swift scope (optional)
	swiftAssetKind := "swiftAssetKind_example" // string | swift asset kind (optional)
	tag := "tag_example" // string | Component tag (optional)
	terraformProvider := "terraformProvider_example" // string | terraform provider (optional)
	terraformNamespace := "terraformNamespace_example" // string | terraform namespace (optional)
	terraformName := "terraformName_example" // string | terraform name (optional)
	yumArchitecture := "yumArchitecture_example" // string | Yum architecture (optional)
	yumName := "yumName_example" // string | Yum package name (optional)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.SearchAPI.ListSearch(context.Background()).ContinuationToken(continuationToken).Sort(sort).Direction(direction).Timeout(timeout).Q(q).Repository(repository).RepositoryName(repositoryName).Format(format).Group(group).Name(name).Version(version).Prerelease(prerelease).LastUpdated(lastUpdated).LastBlobUpdated(lastBlobUpdated).Md5(md5).Sha1(sha1).Sha256(sha256).Sha512(sha512).AnsibleGalaxyNamespace(ansibleGalaxyNamespace).AnsibleGalaxyName(ansibleGalaxyName).AnsibleGalaxyVersion(ansibleGalaxyVersion).ComposerVendor(composerVendor).ComposerPackage(composerPackage).ComposerVersion(composerVersion).ComposerDescription(composerDescription).ComposerKeywords(composerKeywords).ConanBaseVersion(conanBaseVersion).ConanChannel(conanChannel).ConanRevision(conanRevision).ConanPackageId(conanPackageId).ConanPackageRevision(conanPackageRevision).DockerImageName(dockerImageName).DockerImageTag(dockerImageTag).DockerLayerId(dockerLayerId).DockerContentDigest(dockerContentDigest).DockerOs(dockerOs).DockerArchitecture(dockerArchitecture).DockerLabels(dockerLabels).DockerAuthor(dockerAuthor).MavenGroupId(mavenGroupId).MavenArtifactId(mavenArtifactId).MavenBaseVersion(mavenBaseVersion).MavenExtension(mavenExtension).MavenClassifier(mavenClassifier).Gavec(gavec).NpmScope(npmScope).NpmAuthor(npmAuthor).NpmDescription(npmDescription).NpmKeywords(npmKeywords).NpmLicense(npmLicense).NpmTaggedIs(npmTaggedIs).NpmTaggedNot(npmTaggedNot).NugetId(nugetId).NugetTags(nugetTags).NugetTitle(nugetTitle).NugetAuthors(nugetAuthors).NugetDescription(nugetDescription).NugetSummary(nugetSummary).NugetIsPrerelease(nugetIsPrerelease).OciImageName(ociImageName).OciImageTag(ociImageTag).OciContentDigest(ociContentDigest).OpenvsxPublisher(openvsxPublisher).OpenvsxTargetPlatform(openvsxTargetPlatform).P2PluginName(p2PluginName).PubAssetKind(pubAssetKind).PypiClassifiers(pypiClassifiers).PypiDescription(pypiDescription).PypiKeywords(pypiKeywords).PypiSummary(pypiSummary).RawName(rawName).RubygemsDescription(rubygemsDescription).RubygemsPlatform(rubygemsPlatform).RubygemsSummary(rubygemsSummary).SwiftScope(swiftScope).SwiftAssetKind(swiftAssetKind).Tag(tag).TerraformProvider(terraformProvider).TerraformNamespace(terraformNamespace).TerraformName(terraformName).YumArchitecture(yumArchitecture).YumName(yumName).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SearchAPI.ListSearch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSearch`: PageComponentXO
	fmt.Fprintf(os.Stdout, "Response from `SearchAPI.ListSearch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSearchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **continuationToken** | **string** | A token returned by a prior request. If present, the next page of results are returned | 
 **sort** | **string** | The field to sort the results against, if left empty, a sort based on match weight will be used. | 
 **direction** | **string** | The direction to sort records in, defaults to ascending (&#39;asc&#39;) for all sort fields, except version, which defaults to descending (&#39;desc&#39;) | 
 **timeout** | **int32** | How long to wait for search results in seconds. If this value is not provided, the system default timeout will be used. | 
 **q** | **string** | Query by keyword | 
 **repository** | **string** | Repository name | 
 **repositoryName** | **string** | Repository name | 
 **format** | **string** | Query by format | 
 **group** | **string** | Component group | 
 **name** | **string** | Component name | 
 **version** | **string** | Component version | 
 **prerelease** | **string** | Prerelease version flag | 
 **lastUpdated** | **string** | Asset last modified time | 
 **lastBlobUpdated** | **string** | Asset last modified time (UI) | 
 **md5** | **string** | Specific MD5 hash of component&#39;s asset | 
 **sha1** | **string** | Specific SHA-1 hash of component&#39;s asset | 
 **sha256** | **string** | Specific SHA-256 hash of component&#39;s asset | 
 **sha512** | **string** | Specific SHA-512 hash of component&#39;s asset | 
 **ansibleGalaxyNamespace** | **string** | ansible-galaxy namespace | 
 **ansibleGalaxyName** | **string** | ansible-galaxy name | 
 **ansibleGalaxyVersion** | **string** | ansible-galaxy version | 
 **composerVendor** | **string** | Vendor | 
 **composerPackage** | **string** | Package | 
 **composerVersion** | **string** | Version | 
 **composerDescription** | **string** | Composer Description | 
 **composerKeywords** | **string** | Composer Keywords | 
 **conanBaseVersion** | **string** | Conan base version | 
 **conanChannel** | **string** | Conan channel | 
 **conanRevision** | **string** | Conan recipe revision | 
 **conanPackageId** | **string** | Conan package id | 
 **conanPackageRevision** | **string** | Conan package revision | 
 **dockerImageName** | **string** | Docker image name | 
 **dockerImageTag** | **string** | Docker image tag | 
 **dockerLayerId** | **string** | Docker layer ID | 
 **dockerContentDigest** | **string** | Docker content digest | 
 **dockerOs** | **string** | Docker image OS | 
 **dockerArchitecture** | **string** | Docker image architecture | 
 **dockerLabels** | **string** | Docker image labels | 
 **dockerAuthor** | **string** | Docker image author | 
 **mavenGroupId** | **string** | Maven groupId | 
 **mavenArtifactId** | **string** | Maven artifactId | 
 **mavenBaseVersion** | **string** | Maven base version | 
 **mavenExtension** | **string** | Maven extension of component&#39;s asset | 
 **mavenClassifier** | **string** | Maven classifier of component&#39;s asset | 
 **gavec** | **string** | Group asset version extension classifier | 
 **npmScope** | **string** | npm scope | 
 **npmAuthor** | **string** | npm author | 
 **npmDescription** | **string** | npm description | 
 **npmKeywords** | **string** | npm keywords | 
 **npmLicense** | **string** | npm license | 
 **npmTaggedIs** | **string** | npm tagged is | 
 **npmTaggedNot** | **string** | npm tagged not | 
 **nugetId** | **string** | NuGet id | 
 **nugetTags** | **string** | NuGet tags | 
 **nugetTitle** | **string** | NuGet title | 
 **nugetAuthors** | **string** | NuGet authors | 
 **nugetDescription** | **string** | NuGet description | 
 **nugetSummary** | **string** | NuGet summary | 
 **nugetIsPrerelease** | **string** | NuGet prerelease | 
 **ociImageName** | **string** | OCI image name | 
 **ociImageTag** | **string** | OCI image tag | 
 **ociContentDigest** | **string** | OCI content digest | 
 **openvsxPublisher** | **string** | Open VSX extension publisher | 
 **openvsxTargetPlatform** | **string** | Open VSX extension target platform | 
 **p2PluginName** | **string** | p2 plugin name | 
 **pubAssetKind** | **string** | Pub asset kind (PACKAGE, PACKAGE_METADATA, VERSION_METADATA, ADVISORIES) | 
 **pypiClassifiers** | **string** | PyPI classifiers | 
 **pypiDescription** | **string** | PyPI description | 
 **pypiKeywords** | **string** | PyPI keywords | 
 **pypiSummary** | **string** | PyPI summary | 
 **rawName** | **string** | Raw asset filename (basename) | 
 **rubygemsDescription** | **string** | RubyGems description | 
 **rubygemsPlatform** | **string** | RubyGems platform | 
 **rubygemsSummary** | **string** | RubyGems summary | 
 **swiftScope** | **string** | swift scope | 
 **swiftAssetKind** | **string** | swift asset kind | 
 **tag** | **string** | Component tag | 
 **terraformProvider** | **string** | terraform provider | 
 **terraformNamespace** | **string** | terraform namespace | 
 **terraformName** | **string** | terraform name | 
 **yumArchitecture** | **string** | Yum architecture | 
 **yumName** | **string** | Yum package name | 

### Return type

[**PageComponentXO**](PageComponentXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSearchAssets

> PageAssetXO ListSearchAssets(ctx).ContinuationToken(continuationToken).Sort(sort).Direction(direction).Timeout(timeout).Q(q).Repository(repository).RepositoryName(repositoryName).Format(format).Group(group).Name(name).Version(version).Prerelease(prerelease).LastUpdated(lastUpdated).LastBlobUpdated(lastBlobUpdated).Md5(md5).Sha1(sha1).Sha256(sha256).Sha512(sha512).AnsibleGalaxyNamespace(ansibleGalaxyNamespace).AnsibleGalaxyName(ansibleGalaxyName).AnsibleGalaxyVersion(ansibleGalaxyVersion).ComposerVendor(composerVendor).ComposerPackage(composerPackage).ComposerVersion(composerVersion).ComposerDescription(composerDescription).ComposerKeywords(composerKeywords).ConanBaseVersion(conanBaseVersion).ConanChannel(conanChannel).ConanRevision(conanRevision).ConanPackageId(conanPackageId).ConanPackageRevision(conanPackageRevision).DockerImageName(dockerImageName).DockerImageTag(dockerImageTag).DockerLayerId(dockerLayerId).DockerContentDigest(dockerContentDigest).DockerOs(dockerOs).DockerArchitecture(dockerArchitecture).DockerLabels(dockerLabels).DockerAuthor(dockerAuthor).MavenGroupId(mavenGroupId).MavenArtifactId(mavenArtifactId).MavenBaseVersion(mavenBaseVersion).MavenExtension(mavenExtension).MavenClassifier(mavenClassifier).Gavec(gavec).NpmScope(npmScope).NpmAuthor(npmAuthor).NpmDescription(npmDescription).NpmKeywords(npmKeywords).NpmLicense(npmLicense).NpmTaggedIs(npmTaggedIs).NpmTaggedNot(npmTaggedNot).NugetId(nugetId).NugetTags(nugetTags).NugetTitle(nugetTitle).NugetAuthors(nugetAuthors).NugetDescription(nugetDescription).NugetSummary(nugetSummary).NugetIsPrerelease(nugetIsPrerelease).OciImageName(ociImageName).OciImageTag(ociImageTag).OciContentDigest(ociContentDigest).OpenvsxPublisher(openvsxPublisher).OpenvsxTargetPlatform(openvsxTargetPlatform).P2PluginName(p2PluginName).PubAssetKind(pubAssetKind).PypiClassifiers(pypiClassifiers).PypiDescription(pypiDescription).PypiKeywords(pypiKeywords).PypiSummary(pypiSummary).RawName(rawName).RubygemsDescription(rubygemsDescription).RubygemsPlatform(rubygemsPlatform).RubygemsSummary(rubygemsSummary).SwiftScope(swiftScope).SwiftAssetKind(swiftAssetKind).Tag(tag).TerraformProvider(terraformProvider).TerraformNamespace(terraformNamespace).TerraformName(terraformName).YumArchitecture(yumArchitecture).YumName(yumName).Execute()

Search assets



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	continuationToken := "continuationToken_example" // string | A token returned by a prior request. If present, the next page of results are returned (optional)
	sort := "sort_example" // string | The field to sort the results against, if left empty, a sort based on match weight will be used. (optional)
	direction := "direction_example" // string | The direction to sort records in, defaults to ascending ('asc') for all sort fields, except version, which defaults to descending ('desc') (optional)
	timeout := int32(56) // int32 | How long to wait for search results in seconds. If this value is not provided, the system default timeout will be used. (optional)
	q := "q_example" // string | Query by keyword (optional)
	repository := "repository_example" // string | Repository name (optional)
	repositoryName := "repositoryName_example" // string | Repository name (optional)
	format := "format_example" // string | Query by format (optional)
	group := "group_example" // string | Component group (optional)
	name := "name_example" // string | Component name (optional)
	version := "version_example" // string | Component version (optional)
	prerelease := "prerelease_example" // string | Prerelease version flag (optional)
	lastUpdated := "lastUpdated_example" // string | Asset last modified time (optional)
	lastBlobUpdated := "lastBlobUpdated_example" // string | Asset last modified time (UI) (optional)
	md5 := "md5_example" // string | Specific MD5 hash of component's asset (optional)
	sha1 := "sha1_example" // string | Specific SHA-1 hash of component's asset (optional)
	sha256 := "sha256_example" // string | Specific SHA-256 hash of component's asset (optional)
	sha512 := "sha512_example" // string | Specific SHA-512 hash of component's asset (optional)
	ansibleGalaxyNamespace := "ansibleGalaxyNamespace_example" // string | ansible-galaxy namespace (optional)
	ansibleGalaxyName := "ansibleGalaxyName_example" // string | ansible-galaxy name (optional)
	ansibleGalaxyVersion := "ansibleGalaxyVersion_example" // string | ansible-galaxy version (optional)
	composerVendor := "composerVendor_example" // string | Vendor (optional)
	composerPackage := "composerPackage_example" // string | Package (optional)
	composerVersion := "composerVersion_example" // string | Version (optional)
	composerDescription := "composerDescription_example" // string | Composer Description (optional)
	composerKeywords := "composerKeywords_example" // string | Composer Keywords (optional)
	conanBaseVersion := "conanBaseVersion_example" // string | Conan base version (optional)
	conanChannel := "conanChannel_example" // string | Conan channel (optional)
	conanRevision := "conanRevision_example" // string | Conan recipe revision (optional)
	conanPackageId := "conanPackageId_example" // string | Conan package id (optional)
	conanPackageRevision := "conanPackageRevision_example" // string | Conan package revision (optional)
	dockerImageName := "dockerImageName_example" // string | Docker image name (optional)
	dockerImageTag := "dockerImageTag_example" // string | Docker image tag (optional)
	dockerLayerId := "dockerLayerId_example" // string | Docker layer ID (optional)
	dockerContentDigest := "dockerContentDigest_example" // string | Docker content digest (optional)
	dockerOs := "dockerOs_example" // string | Docker image OS (optional)
	dockerArchitecture := "dockerArchitecture_example" // string | Docker image architecture (optional)
	dockerLabels := "dockerLabels_example" // string | Docker image labels (optional)
	dockerAuthor := "dockerAuthor_example" // string | Docker image author (optional)
	mavenGroupId := "mavenGroupId_example" // string | Maven groupId (optional)
	mavenArtifactId := "mavenArtifactId_example" // string | Maven artifactId (optional)
	mavenBaseVersion := "mavenBaseVersion_example" // string | Maven base version (optional)
	mavenExtension := "mavenExtension_example" // string | Maven extension of component's asset (optional)
	mavenClassifier := "mavenClassifier_example" // string | Maven classifier of component's asset (optional)
	gavec := "gavec_example" // string | Group asset version extension classifier (optional)
	npmScope := "npmScope_example" // string | npm scope (optional)
	npmAuthor := "npmAuthor_example" // string | npm author (optional)
	npmDescription := "npmDescription_example" // string | npm description (optional)
	npmKeywords := "npmKeywords_example" // string | npm keywords (optional)
	npmLicense := "npmLicense_example" // string | npm license (optional)
	npmTaggedIs := "npmTaggedIs_example" // string | npm tagged is (optional)
	npmTaggedNot := "npmTaggedNot_example" // string | npm tagged not (optional)
	nugetId := "nugetId_example" // string | NuGet id (optional)
	nugetTags := "nugetTags_example" // string | NuGet tags (optional)
	nugetTitle := "nugetTitle_example" // string | NuGet title (optional)
	nugetAuthors := "nugetAuthors_example" // string | NuGet authors (optional)
	nugetDescription := "nugetDescription_example" // string | NuGet description (optional)
	nugetSummary := "nugetSummary_example" // string | NuGet summary (optional)
	nugetIsPrerelease := "nugetIsPrerelease_example" // string | NuGet prerelease (optional)
	ociImageName := "ociImageName_example" // string | OCI image name (optional)
	ociImageTag := "ociImageTag_example" // string | OCI image tag (optional)
	ociContentDigest := "ociContentDigest_example" // string | OCI content digest (optional)
	openvsxPublisher := "openvsxPublisher_example" // string | Open VSX extension publisher (optional)
	openvsxTargetPlatform := "openvsxTargetPlatform_example" // string | Open VSX extension target platform (optional)
	p2PluginName := "p2PluginName_example" // string | p2 plugin name (optional)
	pubAssetKind := "pubAssetKind_example" // string | Pub asset kind (PACKAGE, PACKAGE_METADATA, VERSION_METADATA, ADVISORIES) (optional)
	pypiClassifiers := "pypiClassifiers_example" // string | PyPI classifiers (optional)
	pypiDescription := "pypiDescription_example" // string | PyPI description (optional)
	pypiKeywords := "pypiKeywords_example" // string | PyPI keywords (optional)
	pypiSummary := "pypiSummary_example" // string | PyPI summary (optional)
	rawName := "rawName_example" // string | Raw asset filename (basename) (optional)
	rubygemsDescription := "rubygemsDescription_example" // string | RubyGems description (optional)
	rubygemsPlatform := "rubygemsPlatform_example" // string | RubyGems platform (optional)
	rubygemsSummary := "rubygemsSummary_example" // string | RubyGems summary (optional)
	swiftScope := "swiftScope_example" // string | swift scope (optional)
	swiftAssetKind := "swiftAssetKind_example" // string | swift asset kind (optional)
	tag := "tag_example" // string | Component tag (optional)
	terraformProvider := "terraformProvider_example" // string | terraform provider (optional)
	terraformNamespace := "terraformNamespace_example" // string | terraform namespace (optional)
	terraformName := "terraformName_example" // string | terraform name (optional)
	yumArchitecture := "yumArchitecture_example" // string | Yum architecture (optional)
	yumName := "yumName_example" // string | Yum package name (optional)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.SearchAPI.ListSearchAssets(context.Background()).ContinuationToken(continuationToken).Sort(sort).Direction(direction).Timeout(timeout).Q(q).Repository(repository).RepositoryName(repositoryName).Format(format).Group(group).Name(name).Version(version).Prerelease(prerelease).LastUpdated(lastUpdated).LastBlobUpdated(lastBlobUpdated).Md5(md5).Sha1(sha1).Sha256(sha256).Sha512(sha512).AnsibleGalaxyNamespace(ansibleGalaxyNamespace).AnsibleGalaxyName(ansibleGalaxyName).AnsibleGalaxyVersion(ansibleGalaxyVersion).ComposerVendor(composerVendor).ComposerPackage(composerPackage).ComposerVersion(composerVersion).ComposerDescription(composerDescription).ComposerKeywords(composerKeywords).ConanBaseVersion(conanBaseVersion).ConanChannel(conanChannel).ConanRevision(conanRevision).ConanPackageId(conanPackageId).ConanPackageRevision(conanPackageRevision).DockerImageName(dockerImageName).DockerImageTag(dockerImageTag).DockerLayerId(dockerLayerId).DockerContentDigest(dockerContentDigest).DockerOs(dockerOs).DockerArchitecture(dockerArchitecture).DockerLabels(dockerLabels).DockerAuthor(dockerAuthor).MavenGroupId(mavenGroupId).MavenArtifactId(mavenArtifactId).MavenBaseVersion(mavenBaseVersion).MavenExtension(mavenExtension).MavenClassifier(mavenClassifier).Gavec(gavec).NpmScope(npmScope).NpmAuthor(npmAuthor).NpmDescription(npmDescription).NpmKeywords(npmKeywords).NpmLicense(npmLicense).NpmTaggedIs(npmTaggedIs).NpmTaggedNot(npmTaggedNot).NugetId(nugetId).NugetTags(nugetTags).NugetTitle(nugetTitle).NugetAuthors(nugetAuthors).NugetDescription(nugetDescription).NugetSummary(nugetSummary).NugetIsPrerelease(nugetIsPrerelease).OciImageName(ociImageName).OciImageTag(ociImageTag).OciContentDigest(ociContentDigest).OpenvsxPublisher(openvsxPublisher).OpenvsxTargetPlatform(openvsxTargetPlatform).P2PluginName(p2PluginName).PubAssetKind(pubAssetKind).PypiClassifiers(pypiClassifiers).PypiDescription(pypiDescription).PypiKeywords(pypiKeywords).PypiSummary(pypiSummary).RawName(rawName).RubygemsDescription(rubygemsDescription).RubygemsPlatform(rubygemsPlatform).RubygemsSummary(rubygemsSummary).SwiftScope(swiftScope).SwiftAssetKind(swiftAssetKind).Tag(tag).TerraformProvider(terraformProvider).TerraformNamespace(terraformNamespace).TerraformName(terraformName).YumArchitecture(yumArchitecture).YumName(yumName).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SearchAPI.ListSearchAssets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSearchAssets`: PageAssetXO
	fmt.Fprintf(os.Stdout, "Response from `SearchAPI.ListSearchAssets`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSearchAssetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **continuationToken** | **string** | A token returned by a prior request. If present, the next page of results are returned | 
 **sort** | **string** | The field to sort the results against, if left empty, a sort based on match weight will be used. | 
 **direction** | **string** | The direction to sort records in, defaults to ascending (&#39;asc&#39;) for all sort fields, except version, which defaults to descending (&#39;desc&#39;) | 
 **timeout** | **int32** | How long to wait for search results in seconds. If this value is not provided, the system default timeout will be used. | 
 **q** | **string** | Query by keyword | 
 **repository** | **string** | Repository name | 
 **repositoryName** | **string** | Repository name | 
 **format** | **string** | Query by format | 
 **group** | **string** | Component group | 
 **name** | **string** | Component name | 
 **version** | **string** | Component version | 
 **prerelease** | **string** | Prerelease version flag | 
 **lastUpdated** | **string** | Asset last modified time | 
 **lastBlobUpdated** | **string** | Asset last modified time (UI) | 
 **md5** | **string** | Specific MD5 hash of component&#39;s asset | 
 **sha1** | **string** | Specific SHA-1 hash of component&#39;s asset | 
 **sha256** | **string** | Specific SHA-256 hash of component&#39;s asset | 
 **sha512** | **string** | Specific SHA-512 hash of component&#39;s asset | 
 **ansibleGalaxyNamespace** | **string** | ansible-galaxy namespace | 
 **ansibleGalaxyName** | **string** | ansible-galaxy name | 
 **ansibleGalaxyVersion** | **string** | ansible-galaxy version | 
 **composerVendor** | **string** | Vendor | 
 **composerPackage** | **string** | Package | 
 **composerVersion** | **string** | Version | 
 **composerDescription** | **string** | Composer Description | 
 **composerKeywords** | **string** | Composer Keywords | 
 **conanBaseVersion** | **string** | Conan base version | 
 **conanChannel** | **string** | Conan channel | 
 **conanRevision** | **string** | Conan recipe revision | 
 **conanPackageId** | **string** | Conan package id | 
 **conanPackageRevision** | **string** | Conan package revision | 
 **dockerImageName** | **string** | Docker image name | 
 **dockerImageTag** | **string** | Docker image tag | 
 **dockerLayerId** | **string** | Docker layer ID | 
 **dockerContentDigest** | **string** | Docker content digest | 
 **dockerOs** | **string** | Docker image OS | 
 **dockerArchitecture** | **string** | Docker image architecture | 
 **dockerLabels** | **string** | Docker image labels | 
 **dockerAuthor** | **string** | Docker image author | 
 **mavenGroupId** | **string** | Maven groupId | 
 **mavenArtifactId** | **string** | Maven artifactId | 
 **mavenBaseVersion** | **string** | Maven base version | 
 **mavenExtension** | **string** | Maven extension of component&#39;s asset | 
 **mavenClassifier** | **string** | Maven classifier of component&#39;s asset | 
 **gavec** | **string** | Group asset version extension classifier | 
 **npmScope** | **string** | npm scope | 
 **npmAuthor** | **string** | npm author | 
 **npmDescription** | **string** | npm description | 
 **npmKeywords** | **string** | npm keywords | 
 **npmLicense** | **string** | npm license | 
 **npmTaggedIs** | **string** | npm tagged is | 
 **npmTaggedNot** | **string** | npm tagged not | 
 **nugetId** | **string** | NuGet id | 
 **nugetTags** | **string** | NuGet tags | 
 **nugetTitle** | **string** | NuGet title | 
 **nugetAuthors** | **string** | NuGet authors | 
 **nugetDescription** | **string** | NuGet description | 
 **nugetSummary** | **string** | NuGet summary | 
 **nugetIsPrerelease** | **string** | NuGet prerelease | 
 **ociImageName** | **string** | OCI image name | 
 **ociImageTag** | **string** | OCI image tag | 
 **ociContentDigest** | **string** | OCI content digest | 
 **openvsxPublisher** | **string** | Open VSX extension publisher | 
 **openvsxTargetPlatform** | **string** | Open VSX extension target platform | 
 **p2PluginName** | **string** | p2 plugin name | 
 **pubAssetKind** | **string** | Pub asset kind (PACKAGE, PACKAGE_METADATA, VERSION_METADATA, ADVISORIES) | 
 **pypiClassifiers** | **string** | PyPI classifiers | 
 **pypiDescription** | **string** | PyPI description | 
 **pypiKeywords** | **string** | PyPI keywords | 
 **pypiSummary** | **string** | PyPI summary | 
 **rawName** | **string** | Raw asset filename (basename) | 
 **rubygemsDescription** | **string** | RubyGems description | 
 **rubygemsPlatform** | **string** | RubyGems platform | 
 **rubygemsSummary** | **string** | RubyGems summary | 
 **swiftScope** | **string** | swift scope | 
 **swiftAssetKind** | **string** | swift asset kind | 
 **tag** | **string** | Component tag | 
 **terraformProvider** | **string** | terraform provider | 
 **terraformNamespace** | **string** | terraform namespace | 
 **terraformName** | **string** | terraform name | 
 **yumArchitecture** | **string** | Yum architecture | 
 **yumName** | **string** | Yum package name | 

### Return type

[**PageAssetXO**](PageAssetXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSearchAssetsDownload

> ListSearchAssetsDownload(ctx).Sort(sort).Direction(direction).Timeout(timeout).Q(q).Repository(repository).RepositoryName(repositoryName).Format(format).Group(group).Name(name).Version(version).Prerelease(prerelease).LastUpdated(lastUpdated).LastBlobUpdated(lastBlobUpdated).Md5(md5).Sha1(sha1).Sha256(sha256).Sha512(sha512).AnsibleGalaxyNamespace(ansibleGalaxyNamespace).AnsibleGalaxyName(ansibleGalaxyName).AnsibleGalaxyVersion(ansibleGalaxyVersion).ComposerVendor(composerVendor).ComposerPackage(composerPackage).ComposerVersion(composerVersion).ComposerDescription(composerDescription).ComposerKeywords(composerKeywords).ConanBaseVersion(conanBaseVersion).ConanChannel(conanChannel).ConanRevision(conanRevision).ConanPackageId(conanPackageId).ConanPackageRevision(conanPackageRevision).DockerImageName(dockerImageName).DockerImageTag(dockerImageTag).DockerLayerId(dockerLayerId).DockerContentDigest(dockerContentDigest).DockerOs(dockerOs).DockerArchitecture(dockerArchitecture).DockerLabels(dockerLabels).DockerAuthor(dockerAuthor).MavenGroupId(mavenGroupId).MavenArtifactId(mavenArtifactId).MavenBaseVersion(mavenBaseVersion).MavenExtension(mavenExtension).MavenClassifier(mavenClassifier).Gavec(gavec).NpmScope(npmScope).NpmAuthor(npmAuthor).NpmDescription(npmDescription).NpmKeywords(npmKeywords).NpmLicense(npmLicense).NpmTaggedIs(npmTaggedIs).NpmTaggedNot(npmTaggedNot).NugetId(nugetId).NugetTags(nugetTags).NugetTitle(nugetTitle).NugetAuthors(nugetAuthors).NugetDescription(nugetDescription).NugetSummary(nugetSummary).NugetIsPrerelease(nugetIsPrerelease).OciImageName(ociImageName).OciImageTag(ociImageTag).OciContentDigest(ociContentDigest).OpenvsxPublisher(openvsxPublisher).OpenvsxTargetPlatform(openvsxTargetPlatform).P2PluginName(p2PluginName).PubAssetKind(pubAssetKind).PypiClassifiers(pypiClassifiers).PypiDescription(pypiDescription).PypiKeywords(pypiKeywords).PypiSummary(pypiSummary).RawName(rawName).RubygemsDescription(rubygemsDescription).RubygemsPlatform(rubygemsPlatform).RubygemsSummary(rubygemsSummary).SwiftScope(swiftScope).SwiftAssetKind(swiftAssetKind).Tag(tag).TerraformProvider(terraformProvider).TerraformNamespace(terraformNamespace).TerraformName(terraformName).YumArchitecture(yumArchitecture).YumName(yumName).Execute()

Search and download asset



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	sort := "sort_example" // string | The field to sort the results against, if left empty and more than 1 result is returned, the request will fail. (optional)
	direction := "direction_example" // string | The direction to sort records in, defaults to ascending ('asc') for all sort fields, except version, which defaults to descending ('desc') (optional)
	timeout := int32(56) // int32 | How long to wait for search results in seconds. If this value is not provided, the system default timeout will be used. (optional)
	q := "q_example" // string | Query by keyword (optional)
	repository := "repository_example" // string | Repository name (optional)
	repositoryName := "repositoryName_example" // string | Repository name (optional)
	format := "format_example" // string | Query by format (optional)
	group := "group_example" // string | Component group (optional)
	name := "name_example" // string | Component name (optional)
	version := "version_example" // string | Component version (optional)
	prerelease := "prerelease_example" // string | Prerelease version flag (optional)
	lastUpdated := "lastUpdated_example" // string | Asset last modified time (optional)
	lastBlobUpdated := "lastBlobUpdated_example" // string | Asset last modified time (UI) (optional)
	md5 := "md5_example" // string | Specific MD5 hash of component's asset (optional)
	sha1 := "sha1_example" // string | Specific SHA-1 hash of component's asset (optional)
	sha256 := "sha256_example" // string | Specific SHA-256 hash of component's asset (optional)
	sha512 := "sha512_example" // string | Specific SHA-512 hash of component's asset (optional)
	ansibleGalaxyNamespace := "ansibleGalaxyNamespace_example" // string | ansible-galaxy namespace (optional)
	ansibleGalaxyName := "ansibleGalaxyName_example" // string | ansible-galaxy name (optional)
	ansibleGalaxyVersion := "ansibleGalaxyVersion_example" // string | ansible-galaxy version (optional)
	composerVendor := "composerVendor_example" // string | Vendor (optional)
	composerPackage := "composerPackage_example" // string | Package (optional)
	composerVersion := "composerVersion_example" // string | Version (optional)
	composerDescription := "composerDescription_example" // string | Composer Description (optional)
	composerKeywords := "composerKeywords_example" // string | Composer Keywords (optional)
	conanBaseVersion := "conanBaseVersion_example" // string | Conan base version (optional)
	conanChannel := "conanChannel_example" // string | Conan channel (optional)
	conanRevision := "conanRevision_example" // string | Conan recipe revision (optional)
	conanPackageId := "conanPackageId_example" // string | Conan package id (optional)
	conanPackageRevision := "conanPackageRevision_example" // string | Conan package revision (optional)
	dockerImageName := "dockerImageName_example" // string | Docker image name (optional)
	dockerImageTag := "dockerImageTag_example" // string | Docker image tag (optional)
	dockerLayerId := "dockerLayerId_example" // string | Docker layer ID (optional)
	dockerContentDigest := "dockerContentDigest_example" // string | Docker content digest (optional)
	dockerOs := "dockerOs_example" // string | Docker image OS (optional)
	dockerArchitecture := "dockerArchitecture_example" // string | Docker image architecture (optional)
	dockerLabels := "dockerLabels_example" // string | Docker image labels (optional)
	dockerAuthor := "dockerAuthor_example" // string | Docker image author (optional)
	mavenGroupId := "mavenGroupId_example" // string | Maven groupId (optional)
	mavenArtifactId := "mavenArtifactId_example" // string | Maven artifactId (optional)
	mavenBaseVersion := "mavenBaseVersion_example" // string | Maven base version (optional)
	mavenExtension := "mavenExtension_example" // string | Maven extension of component's asset (optional)
	mavenClassifier := "mavenClassifier_example" // string | Maven classifier of component's asset (optional)
	gavec := "gavec_example" // string | Group asset version extension classifier (optional)
	npmScope := "npmScope_example" // string | npm scope (optional)
	npmAuthor := "npmAuthor_example" // string | npm author (optional)
	npmDescription := "npmDescription_example" // string | npm description (optional)
	npmKeywords := "npmKeywords_example" // string | npm keywords (optional)
	npmLicense := "npmLicense_example" // string | npm license (optional)
	npmTaggedIs := "npmTaggedIs_example" // string | npm tagged is (optional)
	npmTaggedNot := "npmTaggedNot_example" // string | npm tagged not (optional)
	nugetId := "nugetId_example" // string | NuGet id (optional)
	nugetTags := "nugetTags_example" // string | NuGet tags (optional)
	nugetTitle := "nugetTitle_example" // string | NuGet title (optional)
	nugetAuthors := "nugetAuthors_example" // string | NuGet authors (optional)
	nugetDescription := "nugetDescription_example" // string | NuGet description (optional)
	nugetSummary := "nugetSummary_example" // string | NuGet summary (optional)
	nugetIsPrerelease := "nugetIsPrerelease_example" // string | NuGet prerelease (optional)
	ociImageName := "ociImageName_example" // string | OCI image name (optional)
	ociImageTag := "ociImageTag_example" // string | OCI image tag (optional)
	ociContentDigest := "ociContentDigest_example" // string | OCI content digest (optional)
	openvsxPublisher := "openvsxPublisher_example" // string | Open VSX extension publisher (optional)
	openvsxTargetPlatform := "openvsxTargetPlatform_example" // string | Open VSX extension target platform (optional)
	p2PluginName := "p2PluginName_example" // string | p2 plugin name (optional)
	pubAssetKind := "pubAssetKind_example" // string | Pub asset kind (PACKAGE, PACKAGE_METADATA, VERSION_METADATA, ADVISORIES) (optional)
	pypiClassifiers := "pypiClassifiers_example" // string | PyPI classifiers (optional)
	pypiDescription := "pypiDescription_example" // string | PyPI description (optional)
	pypiKeywords := "pypiKeywords_example" // string | PyPI keywords (optional)
	pypiSummary := "pypiSummary_example" // string | PyPI summary (optional)
	rawName := "rawName_example" // string | Raw asset filename (basename) (optional)
	rubygemsDescription := "rubygemsDescription_example" // string | RubyGems description (optional)
	rubygemsPlatform := "rubygemsPlatform_example" // string | RubyGems platform (optional)
	rubygemsSummary := "rubygemsSummary_example" // string | RubyGems summary (optional)
	swiftScope := "swiftScope_example" // string | swift scope (optional)
	swiftAssetKind := "swiftAssetKind_example" // string | swift asset kind (optional)
	tag := "tag_example" // string | Component tag (optional)
	terraformProvider := "terraformProvider_example" // string | terraform provider (optional)
	terraformNamespace := "terraformNamespace_example" // string | terraform namespace (optional)
	terraformName := "terraformName_example" // string | terraform name (optional)
	yumArchitecture := "yumArchitecture_example" // string | Yum architecture (optional)
	yumName := "yumName_example" // string | Yum package name (optional)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	r, err := apiClient.SearchAPI.ListSearchAssetsDownload(context.Background()).Sort(sort).Direction(direction).Timeout(timeout).Q(q).Repository(repository).RepositoryName(repositoryName).Format(format).Group(group).Name(name).Version(version).Prerelease(prerelease).LastUpdated(lastUpdated).LastBlobUpdated(lastBlobUpdated).Md5(md5).Sha1(sha1).Sha256(sha256).Sha512(sha512).AnsibleGalaxyNamespace(ansibleGalaxyNamespace).AnsibleGalaxyName(ansibleGalaxyName).AnsibleGalaxyVersion(ansibleGalaxyVersion).ComposerVendor(composerVendor).ComposerPackage(composerPackage).ComposerVersion(composerVersion).ComposerDescription(composerDescription).ComposerKeywords(composerKeywords).ConanBaseVersion(conanBaseVersion).ConanChannel(conanChannel).ConanRevision(conanRevision).ConanPackageId(conanPackageId).ConanPackageRevision(conanPackageRevision).DockerImageName(dockerImageName).DockerImageTag(dockerImageTag).DockerLayerId(dockerLayerId).DockerContentDigest(dockerContentDigest).DockerOs(dockerOs).DockerArchitecture(dockerArchitecture).DockerLabels(dockerLabels).DockerAuthor(dockerAuthor).MavenGroupId(mavenGroupId).MavenArtifactId(mavenArtifactId).MavenBaseVersion(mavenBaseVersion).MavenExtension(mavenExtension).MavenClassifier(mavenClassifier).Gavec(gavec).NpmScope(npmScope).NpmAuthor(npmAuthor).NpmDescription(npmDescription).NpmKeywords(npmKeywords).NpmLicense(npmLicense).NpmTaggedIs(npmTaggedIs).NpmTaggedNot(npmTaggedNot).NugetId(nugetId).NugetTags(nugetTags).NugetTitle(nugetTitle).NugetAuthors(nugetAuthors).NugetDescription(nugetDescription).NugetSummary(nugetSummary).NugetIsPrerelease(nugetIsPrerelease).OciImageName(ociImageName).OciImageTag(ociImageTag).OciContentDigest(ociContentDigest).OpenvsxPublisher(openvsxPublisher).OpenvsxTargetPlatform(openvsxTargetPlatform).P2PluginName(p2PluginName).PubAssetKind(pubAssetKind).PypiClassifiers(pypiClassifiers).PypiDescription(pypiDescription).PypiKeywords(pypiKeywords).PypiSummary(pypiSummary).RawName(rawName).RubygemsDescription(rubygemsDescription).RubygemsPlatform(rubygemsPlatform).RubygemsSummary(rubygemsSummary).SwiftScope(swiftScope).SwiftAssetKind(swiftAssetKind).Tag(tag).TerraformProvider(terraformProvider).TerraformNamespace(terraformNamespace).TerraformName(terraformName).YumArchitecture(yumArchitecture).YumName(yumName).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SearchAPI.ListSearchAssetsDownload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSearchAssetsDownloadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sort** | **string** | The field to sort the results against, if left empty and more than 1 result is returned, the request will fail. | 
 **direction** | **string** | The direction to sort records in, defaults to ascending (&#39;asc&#39;) for all sort fields, except version, which defaults to descending (&#39;desc&#39;) | 
 **timeout** | **int32** | How long to wait for search results in seconds. If this value is not provided, the system default timeout will be used. | 
 **q** | **string** | Query by keyword | 
 **repository** | **string** | Repository name | 
 **repositoryName** | **string** | Repository name | 
 **format** | **string** | Query by format | 
 **group** | **string** | Component group | 
 **name** | **string** | Component name | 
 **version** | **string** | Component version | 
 **prerelease** | **string** | Prerelease version flag | 
 **lastUpdated** | **string** | Asset last modified time | 
 **lastBlobUpdated** | **string** | Asset last modified time (UI) | 
 **md5** | **string** | Specific MD5 hash of component&#39;s asset | 
 **sha1** | **string** | Specific SHA-1 hash of component&#39;s asset | 
 **sha256** | **string** | Specific SHA-256 hash of component&#39;s asset | 
 **sha512** | **string** | Specific SHA-512 hash of component&#39;s asset | 
 **ansibleGalaxyNamespace** | **string** | ansible-galaxy namespace | 
 **ansibleGalaxyName** | **string** | ansible-galaxy name | 
 **ansibleGalaxyVersion** | **string** | ansible-galaxy version | 
 **composerVendor** | **string** | Vendor | 
 **composerPackage** | **string** | Package | 
 **composerVersion** | **string** | Version | 
 **composerDescription** | **string** | Composer Description | 
 **composerKeywords** | **string** | Composer Keywords | 
 **conanBaseVersion** | **string** | Conan base version | 
 **conanChannel** | **string** | Conan channel | 
 **conanRevision** | **string** | Conan recipe revision | 
 **conanPackageId** | **string** | Conan package id | 
 **conanPackageRevision** | **string** | Conan package revision | 
 **dockerImageName** | **string** | Docker image name | 
 **dockerImageTag** | **string** | Docker image tag | 
 **dockerLayerId** | **string** | Docker layer ID | 
 **dockerContentDigest** | **string** | Docker content digest | 
 **dockerOs** | **string** | Docker image OS | 
 **dockerArchitecture** | **string** | Docker image architecture | 
 **dockerLabels** | **string** | Docker image labels | 
 **dockerAuthor** | **string** | Docker image author | 
 **mavenGroupId** | **string** | Maven groupId | 
 **mavenArtifactId** | **string** | Maven artifactId | 
 **mavenBaseVersion** | **string** | Maven base version | 
 **mavenExtension** | **string** | Maven extension of component&#39;s asset | 
 **mavenClassifier** | **string** | Maven classifier of component&#39;s asset | 
 **gavec** | **string** | Group asset version extension classifier | 
 **npmScope** | **string** | npm scope | 
 **npmAuthor** | **string** | npm author | 
 **npmDescription** | **string** | npm description | 
 **npmKeywords** | **string** | npm keywords | 
 **npmLicense** | **string** | npm license | 
 **npmTaggedIs** | **string** | npm tagged is | 
 **npmTaggedNot** | **string** | npm tagged not | 
 **nugetId** | **string** | NuGet id | 
 **nugetTags** | **string** | NuGet tags | 
 **nugetTitle** | **string** | NuGet title | 
 **nugetAuthors** | **string** | NuGet authors | 
 **nugetDescription** | **string** | NuGet description | 
 **nugetSummary** | **string** | NuGet summary | 
 **nugetIsPrerelease** | **string** | NuGet prerelease | 
 **ociImageName** | **string** | OCI image name | 
 **ociImageTag** | **string** | OCI image tag | 
 **ociContentDigest** | **string** | OCI content digest | 
 **openvsxPublisher** | **string** | Open VSX extension publisher | 
 **openvsxTargetPlatform** | **string** | Open VSX extension target platform | 
 **p2PluginName** | **string** | p2 plugin name | 
 **pubAssetKind** | **string** | Pub asset kind (PACKAGE, PACKAGE_METADATA, VERSION_METADATA, ADVISORIES) | 
 **pypiClassifiers** | **string** | PyPI classifiers | 
 **pypiDescription** | **string** | PyPI description | 
 **pypiKeywords** | **string** | PyPI keywords | 
 **pypiSummary** | **string** | PyPI summary | 
 **rawName** | **string** | Raw asset filename (basename) | 
 **rubygemsDescription** | **string** | RubyGems description | 
 **rubygemsPlatform** | **string** | RubyGems platform | 
 **rubygemsSummary** | **string** | RubyGems summary | 
 **swiftScope** | **string** | swift scope | 
 **swiftAssetKind** | **string** | swift asset kind | 
 **tag** | **string** | Component tag | 
 **terraformProvider** | **string** | terraform provider | 
 **terraformNamespace** | **string** | terraform namespace | 
 **terraformName** | **string** | terraform name | 
 **yumArchitecture** | **string** | Yum architecture | 
 **yumName** | **string** | Yum package name | 

### Return type

 (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSearchRepositories

> RepositoriesForVersionResponse ListSearchRepositories(ctx).Format(format).Name(name).Namespace(namespace).Version(version).MavenBaseVersion(mavenBaseVersion).Execute()

List the repositories that contain a specific component version



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	format := "format_example" // string | The repository format to search, for example 'maven2', 'npm' or 'nuget'.
	name := "name_example" // string | The component name.
	namespace := "namespace_example" // string | The component namespace (the Maven group). May be omitted or left blank for formats that have no namespace. (optional)
	version := "version_example" // string | The exact component version to find repositories for. Required unless 'maven.baseVersion' is supplied. (optional)
	mavenBaseVersion := "mavenBaseVersion_example" // string | For Maven 2 snapshot searches, the base version (for example '1.2.3-SNAPSHOT'), which matches every timestamped build that shares that base version. Supply this instead of 'version'; the per-repository version counts are then reported per base version rather than per timestamped build. (optional)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.SearchAPI.ListSearchRepositories(context.Background()).Format(format).Name(name).Namespace(namespace).Version(version).MavenBaseVersion(mavenBaseVersion).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SearchAPI.ListSearchRepositories``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSearchRepositories`: RepositoriesForVersionResponse
	fmt.Fprintf(os.Stdout, "Response from `SearchAPI.ListSearchRepositories`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSearchRepositoriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **string** | The repository format to search, for example &#39;maven2&#39;, &#39;npm&#39; or &#39;nuget&#39;. | 
 **name** | **string** | The component name. | 
 **namespace** | **string** | The component namespace (the Maven group). May be omitted or left blank for formats that have no namespace. | 
 **version** | **string** | The exact component version to find repositories for. Required unless &#39;maven.baseVersion&#39; is supplied. | 
 **mavenBaseVersion** | **string** | For Maven 2 snapshot searches, the base version (for example &#39;1.2.3-SNAPSHOT&#39;), which matches every timestamped build that shares that base version. Supply this instead of &#39;version&#39;; the per-repository version counts are then reported per base version rather than per timestamped build. | 

### Return type

[**RepositoriesForVersionResponse**](RepositoriesForVersionResponse.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSearchSuggest

> []SuggestXO ListSearchSuggest(ctx).Q(q).Format(format).Limit(limit).Execute()

Get search suggestions for autocomplete



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	q := "q_example" // string | Search query (minimum 2 characters)
	format := "format_example" // string | Filter by format (e.g., maven2, npm, pypi) (optional)
	limit := int32(56) // int32 | Maximum number of suggestions (default: 10, max: 20) (optional)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.SearchAPI.ListSearchSuggest(context.Background()).Q(q).Format(format).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SearchAPI.ListSearchSuggest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSearchSuggest`: []SuggestXO
	fmt.Fprintf(os.Stdout, "Response from `SearchAPI.ListSearchSuggest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSearchSuggestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** | Search query (minimum 2 characters) | 
 **format** | **string** | Filter by format (e.g., maven2, npm, pypi) | 
 **limit** | **int32** | Maximum number of suggestions (default: 10, max: 20) | 

### Return type

[**[]SuggestXO**](SuggestXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListSearchVersions

> ComponentVersionsPageXO ListSearchVersions(ctx).Format(format).Name(name).Group(group).Version(version).Page(page).Size(size).Sort(sort).Direction(direction).Execute()

Browse the distinct versions of a component

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	format := "format_example" // string | Component format (e.g., maven2, npm, nuget)
	name := "name_example" // string | Component name
	group := "group_example" // string | Component namespace or group; omit for formats without one (optional)
	version := "version_example" // string | Filter to versions containing this substring (optional)
	page := int32(56) // int32 | Zero-based page index (optional) (default to 0)
	size := int32(56) // int32 | Page size, 1 to 250 (optional) (default to 20)
	sort := "sort_example" // string | Sort key: version, lastUpdated, or repositories (optional) (default to "version")
	direction := "direction_example" // string | Sort direction: asc or desc (optional) (default to "desc")

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.SearchAPI.ListSearchVersions(context.Background()).Format(format).Name(name).Group(group).Version(version).Page(page).Size(size).Sort(sort).Direction(direction).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SearchAPI.ListSearchVersions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListSearchVersions`: ComponentVersionsPageXO
	fmt.Fprintf(os.Stdout, "Response from `SearchAPI.ListSearchVersions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSearchVersionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **string** | Component format (e.g., maven2, npm, nuget) | 
 **name** | **string** | Component name | 
 **group** | **string** | Component namespace or group; omit for formats without one | 
 **version** | **string** | Filter to versions containing this substring | 
 **page** | **int32** | Zero-based page index | [default to 0]
 **size** | **int32** | Page size, 1 to 250 | [default to 20]
 **sort** | **string** | Sort key: version, lastUpdated, or repositories | [default to &quot;version&quot;]
 **direction** | **string** | Sort direction: asc or desc | [default to &quot;desc&quot;]

### Return type

[**ComponentVersionsPageXO**](ComponentVersionsPageXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

